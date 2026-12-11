# Hardening plan (0.3.0) — PROPOSED

> **Status: proposal, no code written.** Produced from a full read of the
> 0.2.0 tree at `a834e87`. Findings are grounded in `file:symbol`
> references rather than line numbers (they drift). Two of them were
> confirmed with a temporary whitebox test that has since been removed:
> a granted vote persists `votedFor = -1`, and adopting a higher term via
> `AppendEntries` persists nothing at all.
>
> This follows the `PLAN.md` (0.2.0) precedent: it is the implementation
> record, worked ticket by ticket on a `0.3.0` branch, one PR per ticket
> into `0.3.0`, then `0.3.0` → `dev` → `main`.

## Goal

Make distribKV survive the failures a Raft implementation is supposed to
survive: crash/restart, lost RPC responses, network partitions, and a
stale leader. The 0.2.0 implementation is structurally sound — builds
clean, `go vet` clean, `go test -race ./...` green, raft at 86.2%
coverage — but several correctness paths were never exercised because
the test harness has no fault injection.

**Non-goals** (unchanged from 0.2.0 scope): membership changes, ReadIndex
/ leases for reads, chunked `InstallSnapshot`, TLS/auth. These stay out
unless a ticket says otherwise.

## Findings → tickets

| # | Finding | Ticket |
|---|---------|--------|
| 1 | Granted vote persists stale `votedFor` | A1 |
| 2 | Higher-term adoption never persisted | A1 |
| 3 | Dedup inert end-to-end; `Append` duplicates on retry | B1 |
| 4 | Two-file snapshot write not crash-atomic; recovery can't detect it | A2 |
| 5 | Full `applyCh` during `InstallSnapshot` desynchronises KV | A3 |
| 6 | 4 MiB snapshot cap equals gRPC's default receive limit | A4 |
| 7 | Leader with no quorum never steps down | C1 |
| 8 | `nextIndex` backtracking is a retry storm | C2 |
| 9 | `Clerk.Get` can panic; error swallowing; data race | B3 |
| 10 | `Kill` drain races the apply loop; apply loop never stops | D1 |
| 11 | Dedup TTL shorter than the client retry window | B2 |
| 12 | `snapshot_threshold: 0` ⇒ restart loses KV state; log never replays | A2, D5 |
| — | No partition tests, no CI | E1, E2 |
| — | Persistence cost, directory fsync, snapshot checksum | D5 |
| — | No metrics; health always `SERVING` | D3, D2 |
| — | `-id 0` rejected by main but legal in config | D5 |

---

## Workstream E — enabling test infrastructure

Build this first. A1/A2's regression tests do not need it (direct
handler calls are enough), but everything in C, B1's retry test, and A3's
end-to-end validation do.

### E1 — Partition and fault-injection harness

**Why.** `AGENTS.md` mandates "test with network partitions and node
failures", but `raft/election_internal_test.go`'s `testCluster` registers
plain `raftpb.RaftServer`s with no interceptor. Every failure-path test
today is a direct handler call, which cannot reproduce the orderings that
matter.

**Build.**
- Wrap each node's service in a decorator that consults a shared
  `Blocker` before delegating: `{blocked map[[2]int]bool}` keyed
  `(fromNode, toNode)`, with RWMutex. The decorator can identify the
  sender from `req.LeaderId` / `req.CandidateId`; the destination is the
  decorator's node id.
- Blocked calls return `codes.Unavailable` immediately (a dropped
  message) rather than hanging, so tests stay fast. Optionally add a
  `dropNext` counter for "deliver N, then drop".
- Expose `tc.isolate(id)`, `tc.heal()`, `tc.stop(id)` / `tc.restart(id)`
  (restart reuses the node's `Persister`; for disk-recovery tests use a
  `FilePersister` + `t.TempDir()` in a separate helper).
- Add a **response-drop** seam for B1: a client-side interceptor that
  performs the RPC and then returns `codes.Unavailable` for the first
  matching call, simulating a committed write whose response was lost.

**Tests (the suite this ticket exists for).**
- Isolated leader: writes do not commit; once C1 lands, the isolated node
  is no longer leader within a bounded time.
- Isolated follower: the majority still commits and the follower catches
  up on heal.
- Old leader rejoins: steps down, accepts the new leader, log converges.
- Snapshot catch-up across a partition (end-to-end version of the
  existing whitebox `TestSendAppendEntries_FallsBackToInstallSnapshot`).
- Full-cluster stop/start with a `FilePersister`: committed writes are
  present after recovery (depends on A2).
- Response-drop retry applies an `Append` exactly once (depends on B1).

**Done when.** No raw `time.Sleep`; `require.Eventually` for every async
assertion; the suite passes 20× under `-race` with no flakes (randomized
election timeouts already guard split votes).

### E2 — CI

**Build.** `.github/workflows/ci.yml`: `gofmt -l` (fail on output),
`go vet ./...`, `go test -race -cover ./...`, `govulncheck ./...`, module
cache. Pin Go to the `go.mod` version (1.25).

**Done when.** It runs on PRs into `dev` and `0.3.0` and is green.

---

## Workstream A — durability and crash consistency (P0)

### A1 — Persist term and vote before responding

**Why.** `RequestVote` calls `persist()` *before* assigning
`r.votedFor = candidateId` (`raft/election.go`, `RequestVote`), so the
durable record keeps the old vote. `AppendEntries` on a higher term,
`RequestVote` on a higher term, and `stepDown` mutate `currentTerm`
without persisting at all. Both classes let a restarted node vote twice
in one term.

**Fix.**
- `RequestVote`: set `votedFor`, persist, roll back to the previous value
  on error, then respond.
- `AppendEntries`: when adopting a higher term, persist before the
  follow-up work; on persist failure return an error (the leader will
  retry).
- `stepDown`: persist the new term and vote. It is called under `r.mu`
  from several paths; make the error visible to callers that can
  propagate it, and log loudly where they cannot.
- `becomeCandidate`: on persist failure, restore the previous term/state
  and re-arm the election timer (today it leaves a Candidate with no
  timer — a liveness hole on a full disk).

**Tests.** `TestRequestVote_PersistedVoteSurvivesRestart` (grant, then
`NewRaft` on the same persister, assert `VotedFor` and that a second
candidate is rejected). `TestAppendEntries_HigherTermPersisted`,
`TestStepDown_PersistsTerm`. Fault-inject with
`MemoryPersister.SetSaveErr` and assert in-memory state is rolled back.

**Risk.** `stepDown` gains an error path; callers are all under `r.mu`,
so return an error and let the RPC handler surface it.

### A2 — Crash-atomic persistence and log replay on recovery

**Why (the most serious finding).** Snapshot and raft-state are two files
written in sequence, and raft-state does not record `logBase`:

- `Raft.Snapshot` persists raft-state (truncated log) and *then*
  `SaveSnapshot`. A crash in between leaves a truncated log with no
  snapshot. On restart `logBase = 0` over a log whose first index is
  `N+1`; every `idx - logBase - 1` computation is wrong and the node can
  never catch up.
- The reverse window (snapshot saved, state write failed) leaves old
  entries in the log. Restart sets `logBase = snapshotIndex` but never
  trims entries at or below it, so `log[i-logBase-1]` silently returns
  the **wrong entry**.
- Because `commitIndex` is not persisted, recovery sets it to the log
  tail, which may include entries that never committed. That is why
  `loadPersistedState` also sets `lastApplied = commitIndex` when there
  is no snapshot — a workaround that makes restart lose all KV state.
  It also means "just replay the log" is **unsafe** until `commitIndex`
  is persisted.

**Fix.**
1. Add `SchemaVersion`, `LogBase`, and `CommitIndex` to
   `raft.persistentState`. Old 0.2.0 files decode with zero values and
   `SchemaVersion == 0`; for those, keep today's legacy floor and log a
   warning (one-way upgrade path, no silent behavior change).
2. Write **snapshot first, then raft-state** in both `Snapshot` and
   `InstallSnapshot`. If the second write fails, in-memory state must be
   rolled back so memory == disk.
3. Recovery order: load raft-state, load snapshot, then
   - set `logBase = max(persistedLogBase, snapshotIndex)`;
   - **drop entries with `Index <= logBase`** and verify contiguity
     (`log[i].Index == logBase + i + 1`); on the first gap, truncate
     there and log an error (a shorter log is safe — a majority has the
     entries, and the leader repairs this node);
   - `commitIndex = clamp(persistedCommitIndex, lastApplied, log tail)`
     with `lastApplied = max(logBase, snapshotIndex)`;
   - if `lastApplied < commitIndex`, signal `commitCh` from `Start()` so
     the tail is replayed exactly once onto the snapshot-restored state.
4. `Snapshot()` must compute the tail and new base first, persist, and
   only then publish the new in-memory view — or roll back on error. The
   invariant to state in the code: *on any error, in-memory state equals
   durable state*.

**Tests.**
- Extend `MemoryPersister` with independent fault injection for
  `SaveSnapshot` (`SetSnapshotSaveErr`) so the crash windows are
  testable.
- `TestSnapshot_CrashBetweenSnapshotAndState`: snapshot succeeds, state
  write fails, reload; assert the node recovers to a consistent log
  (`logBase` matches the snapshot, contiguity holds, no wrong-entry
  reads).
- `TestSnapshot_CrashBetweenStateAndSnapshot` (legacy ordering scenario):
  assert recovery trims stale entries rather than returning wrong ones.
- `TestRecovery_ReplaysPersistedLogWithoutSnapshot`: three committed
  entries, no snapshot, restart, assert the KV map is rebuilt and a Get
  sees all writes.
- `TestRecovery_DoesNotApplyUncommittedTail`: persist two committed and
  one uncommitted entry, restart, assert only the committed prefix is
  applied.
- `TestRecovery_OldSchemaFileKeepsLegacyBehavior`.

**Risk.** Changing recovery semantics touches every restart test; expect
to update `TestLoadPersistedState_NoSnapshotKeepsLegacyFloor` and
`TestStart_RestartRecoversRaftAndAcceptsNewWrites`. Land A1 first (same
files, same persist invariant).

### A3 — Guaranteed snapshot delivery to the state machine

**Why.** `InstallSnapshot` mutates and persists state, then fails the RPC
if `applyCh` is full. The leader retries; the retry hits
`lastIdx <= commitIndex` and is discarded as a benign duplicate, so the
`SnapshotValid` message is never delivered. Raft believes the snapshot is
applied; KV never rehydrates. Silent divergence.

**Fix (preferred).** Add `pendingSnapshot *ApplyMsg` under `r.mu`. The
handler installs state, persists, sets `pendingSnapshot`, signals
`commitCh`, and responds success. `applyLoop` delivers `pendingSnapshot`
**before** any command messages (it already owns all sends on `applyCh`,
and FIFO on the channel keeps earlier commands ahead of it). Because
`lastApplied` is already `lastIdx`, no command at or below the snapshot is
re-sent, so ordering is preserved and the RPC never blocks on a slow
consumer.

**Fallback if the above proves messy:** deliver with a bounded blocking
send *before* responding, and on timeout return an error that re-queues
rather than being treated as a duplicate — but that needs the same
pending-marker anyway, so prefer the first design.

**Tests.** `TestInstallSnapshot_ApplyChFull_StillDelivers`: fill
`applyCh`, call `InstallSnapshot`, drain the channel, assert exactly one
`SnapshotValid` message with the right index arrives and the response was
successful. `TestInstallSnapshot_RetryDoesNotDropRehydration`.

**Depends on** A2 (same install path).

### A4 — gRPC message size vs snapshot cap

**Why.** `maxSnapshotBytes` is 4 MiB; gRPC's default receive limit is
4 MiB. A cap-sized snapshot plus proto framing is rejected with
`ResourceExhausted`, so the largest legal snapshot can never transfer.

**Fix.** Set explicit `grpc.MaxSendMsgSize` / `grpc.MaxRecvMsgSize` to
8 MiB on both the server (`server/grpc.go`) and every client
(`ensureConnected`, Clerk, healthcheck) — or lower the cap to 3 MiB. Keep
the cap and the transport limit in one place with a comment tying them
together.

**Tests.** `TestInstallSnapshot_AtCapTransfers` (build a snapshot of
exactly `maxSnapshotBytes`, send it over a real gRPC connection).

---

## Workstream B — client semantics (P0)

### B1 — Dedup end-to-end

**Why.** Dedup is dead code in production:
- `proto/kv.proto` request messages have no `client_id` / `sequence_num`.
- `kv.Server.Put/Append` build `Op` without them.
- `Clerk.Do` mints a **new** sequence number on every attempt
  (`clerk.go`, inside the retry loop). The comment says retries get a new
  seq "so the server dedupes correctly"; dedup requires the *same* seq on
  retry. `Put` is saved by idempotence; `Append` duplicates.

**Fix.**
- Add `int64 client_id = 3; int64 sequence_num = 4;` to `PutRequest` and
  `AppendRequest` (additive; `make proto`).
- Handlers pass both into `Op`.
- `Clerk.Do`: generate the sequence **once, before the loop**, and reuse
  it for every attempt. Keep the atomic counter for cross-op ordering.
- Validate on the server that a retry of an already-applied seq returns
  the cached result even if the first attempt's response was lost.

**Tests.** With E1's response-drop seam: `Append("k","x")` where the
first response is dropped; assert the final value is `"x"` once, not
`"xx"`. `TestClerk_RetryReusesSequenceNum` (unit).

**Depends on** E1 for the integration test.

### B2 — Dedup retention vs the retry window

**Why.** TTL is 10s; `MaxClerkAttempts` × 1s backoff is ~16 minutes. A
response lost for longer than the TTL re-executes the op. The 100/client
cap can also evict a still-retryable op under concurrent use of one
Clerk.

**Fix.** Either raise `duplicateCacheExpiry` above the retry horizon
(e.g. 30 min) and document the memory trade-off, or keep the latest
`K` sequence numbers per client regardless of age, evicting below the
oldest still-retryable seq. Prefer the simple TTL change first; note in
`AGENTS.md` that correctness depends on `TTL > max retry horizon`.

**Tests.** `TestDedup_CachedResultSurvivesLongRetry` (inject a timestamp
older than the old TTL but inside the new one). Keep the existing expiry
test meaningful with the new constant.

**Depends on** B1.

### B3 — Clerk availability and thread safety

**Why (`kv/clerk.go`).**
- `pickServer` round-robins on `seqNum`, which only `Do` increments. A
  Get-only client retries the same server 1000× and panics if it is down.
- `Get` never checks `resp.Success`; server errors come back as `""`.
- `ck.leaderId` is read/written without the mutex while `updateLeader`
  uses it — a data race if a Clerk is shared.

**Fix.** Separate round-robin counter (`atomic.Uint64`) advanced on every
attempt; guard `leaderId` with `ck.mu` in `pickServer`, `Get`, and `Do`;
distinguish key-not-found from transport/server errors in the Clerk API
(e.g. return `(string, error)` from a new `GetWithError`, keeping `Get`
for compatibility) so `ErrTimeout` doesn't look like an empty value.

**Tests.** `TestClerk_GetSkipsDeadServer` (one node stopped, Get still
succeeds). `TestClerk_ConcurrentUse` under `-race` with a shared Clerk.

---

## Workstream C — liveness (P1)

### C1 — Check quorum: stale leaders step down

**Why.** A partitioned leader keeps accepting writes and burns the full
5s in `ReplicateCommand` before returning a generic failure. Clients see
timeouts instead of `wrong_leader`, and failover waits for the next
client to discover the truth.

**Fix.** Track `lastContact` per peer (already a field, currently
diagnostic only): update it on any successful reply. On each heartbeat
tick, if fewer than a majority (including self) were contacted within
`electionTimeoutMax`, `stepDown(currentTerm)` (persisting per A1) so the
node reports `wrong_leader` immediately.

**Tests.** E1 isolate the leader; assert it stops being leader within
`~2× electionTimeoutMax` and that a new leader is elected in the
majority. Assert clients get `wrong_leader` rather than a 5s timeout.

**Depends on** A1 (persisted step-down) and E1.

### C2 — Fast backup instead of one-index-per-RPC

**Why.** On a rejected `AppendEntries`, the leader decrements
`nextIndex` by one and immediately respawns with no backoff. A 10k-entry
gap is 10k round trips, and a flapping peer can amplify it.

**Fix.** Extend `AppendEntriesResponse` with `ConflictIndex` (and
optionally `ConflictTerm`) — additive proto change. Follower computes:
no entry at `prevLogIndex` → `ConflictIndex = lastLogIndex + 1` (or
`logBase + 1`); term mismatch → first index of the conflicting term.
Leader jumps `nextIndex` to the hint, clamped to `[logBase+1,
matchIndex+1]`.

**Tests.** Whitebox: divergence of 100 entries, assert nextIndex jumps in
one retry. Partition/heal with a long gap, assert catch-up time is
bounded (not one RPC per entry).

**Depends on** E1.

### C3 — PreVote (optional, last)

**Why.** A node rejoining after a partition can bump terms and depose a
healthy leader. Not a safety bug; a stability one.

**Fix.** Pre-vote round at `term+1` without incrementing the term; only a
successful pre-vote starts a real election. Add `PreVote bool` to
`RequestVoteRequest` (additive) rather than a new RPC.

**Tests.** E1: isolate a node for several election timeouts, heal;
assert the leader's term does not advance.

---

## Workstream D — lifecycle, observability, ops

### D1 — KV shutdown ordering

**Why.** `kv.Server.Kill` drains `applyCh` in competition with
`applyLoop` and discards whatever it wins; `applyLoop` itself never
stops (the comment claims the drain closes `applyCh`; it does not). The
drain only exists so Raft's apply loop doesn't block in
`WaitGroup.Wait`.

**Fix.** Give the KV apply loop a `Stop()`/`WaitGroup`: `Kill` sets
`dead`, closes `shutdownCh`, stops the apply loop, waits for it, *then*
drains `applyCh` for Raft's benefit. Document the policy: discarded
entries are safe exactly because A2 replays up to the persisted
`commitIndex` on restart.

**Tests.** `TestKill_StopsApplyLoop` (goroutine count or a WaitGroup
assertion), `TestKill_DrainDoesNotRaceApplyLoop` under `-race`, and a
restart test proving no committed write is lost across
`rf.Shutdown → kv.Kill`.

**Depends on** A2 for the safety claim.

### D2 — Status-aware health check

**Why.** `health.Check` always returns `SERVING`, so a node whose apply
loop is wedged passes the Docker healthcheck.

**Fix.** Add `Raft.Status()` returning `{leader, leaderId,
lastContactAge, applyLag}` and have `Check` return `NOT_SERVING` when the
node has had no leader contact for `> 3× electionTimeoutMax` (with a
startup grace period). Keep it cheap and lock-free-ish (atomics or a
single `r.mu` read).

**Tests.** `TestHealth_NotServingWithoutLeaderContact`, and
`TestHealth_ServingDuringStartupGrace`.

**Depends on** C1 for `lastContact` semantics.

### D3 — Metrics

**Why.** A distributed system with only logs is hard to operate and hard
to demonstrate in a portfolio.

**Fix.** Minimal dependency footprint: `expvar` or a single Prometheus
`/metrics` handler. Export `current_term`, `is_leader`,
`commit_index`, `last_applied`, `apply_lag`, `log_length`,
`elections_started`, `leader_changes`, `snapshot_bytes`,
`persist_duration_seconds` (histogram or expvar map).

**Tests.** Assert the counters move on the expected transitions; no
golden-output tests.

### D4 — Persistence format and integrity

**Why (P2).** Every append rewrites the whole log as indented JSON with
base64 payloads: O(n) per write, ~33% inflation, and the fsync cost per
heartbeat that modifies the log. `atomicWrite` does not fsync the parent
directory, so a rename can be lost on power failure. `snapshot.bin` has a
magic but no checksum.

**Fix, sequenced.**
1. Add a CRC32C over the snapshot payload (bump the header version).
2. fsync the directory after `rename`.
3. Append-only log segments + periodic checkpoint, replacing full-log
   JSON rewrites. Keep `FilePersister` as an adapter behind the existing
   `Persister` interface so this is invisible to Raft.

**Tests.** Corrupt-payload rejection, crash-truncated segment recovery,
and a benchmark showing write cost is independent of log length.

**Depends on** A2 (same file format).

### D5 — Config and ops consistency

**Fix.**
- Accept `-id 0` in `cmd/kvserver` (config allows it) or reject it in
  config validation; pick one.
- Once A2 lands, set `snapshot_threshold` to a non-zero default (e.g.
  1000) in both `configs/cluster.yaml` and `configs/cluster-docker.yaml`,
  so restart recovery works out of the box.
- Document in `AGENTS.md` that `0` disables snapshots and what that means
  for restart durability.

**Tests.** Config test for the chosen id rule; a docker-compose smoke run
with snapshots enabled.

---

## Sequencing and blocking edges

Work blockers-first. Tickets in the same wave may run in parallel only if
they do not touch the same files.

```text
Wave 0 (enablers + isolated fixes)
  E1  partition/response-drop harness
  E2  CI
  A1  persist term/vote before responding
  A4  gRPC message size

Wave 1
  A2  crash-atomic persistence + replay        (after A1)
  B1  dedup end-to-end                          (after E1)
  B3  Clerk availability                        (independent)

Wave 2
  A3  snapshot delivery                         (after A2)
  B2  dedup retention                           (after B1)
  C2  fast backup                               (after E1)
  D1  KV shutdown ordering                      (after A2)
  D5  config defaults                           (after A2 for the snapshot default)

Wave 3
  C1  check quorum                              (after A1, E1)
  D2  status-aware health                       (after C1)
  D3  metrics

Wave 4
  C3  PreVote                                   (after C1)
  D4  persistence format                        (after A2; largest ticket)
```

**Branch and PR cadence.** `0.3.0` off `main`; one PR per ticket into
`0.3.0`; `0.3.0` → `dev` → `main` when the wave is complete, mirroring
0.2.0. Do not bundle A1 and A2: both touch persistence, but A1 is a
two-function fix and should be reviewable on its own.

## Verification gates (every ticket)

- The regression test is written first and fails for the right reason.
- `gofmt -l .` empty, `go vet ./...` clean.
- `go test -race ./...` green; new async assertions use
  `require.Eventually`, never `time.Sleep`.
- Any new fault injection goes through `Persister` or the E1 harness —
  no test-only fields in production structs.
- `-cover` does not regress below the current package numbers
  (raft 86.2%, kv 65.1%, server 81.4%, config 92.3%).
- Update `AGENTS.md` in the same PR when an invariant changes
  (persist-before-respond, recovery floor, dedup contract).

## Definition of done for 0.3.0

- All P0 tickets merged; E1's partition suite runs in CI on every PR.
- Killing any node at any point and restarting it never loses an
  acknowledged write and never applies an uncommitted one.
- A client retry (including a lost response) applies a write exactly
  once.
- An isolated leader steps down within a bounded time and reports
  `wrong_leader` promptly.
- `snapshot_threshold > 0` in both shipped configs, and restart recovery
  is exercised by an end-to-end test.
- `AGENTS.md` describes the persistence format, recovery rules, and
  dedup contract as shipped, with this plan retained as the record.

## Open decisions (need an answer before the named ticket starts)

1. **Dedup retention (B2):** raise the TTL, or keep the last K seqs per
   client? The TTL change is a two-line fix and covers the actual retry
   horizon; the K-seq approach is more precise but bumps snapshot size.
2. **Metrics (D3):** stdlib `expvar` (no dependency) vs Prometheus client
   (standard exposition). Prometheus is more portfolio-realistic; expvar
   keeps `go.mod` at four direct deps.
3. **A2 schema migration:** keep old 0.2.0 state files readable with the
   legacy floor, or require a fresh data dir (simpler, but hostile to
   anyone running the Docker stack)? The plan assumes the former.
4. **Check-quorum strictness (C1):** require a majority contact within
   one `electionTimeoutMax`, or `2×`? One is correct and aggressive; two
   is gentler on slow networks.
