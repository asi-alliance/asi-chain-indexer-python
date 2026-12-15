# Operations guide

This guide keeps the long operational detail that the [README](../README.md)
summarizes: block finality, historical backfill, retention-swept observers,
ancestor recovery, pending deploys and alerting. The Python indexer is legacy;
new deployments should use the
[Rust indexer](https://github.com/asi-alliance/asi-chain-indexer-rust).

## Block finality

The indexer checks each stored `unfinalized` block hash with the observer's
`isFinalized` gRPC method. Siblings at the same height can finalize at different
times, including blocks without deploys. Only a positive verdict promotes a row.
The migration 008 trigger updates the finalized count served by Hasura;
pre-008 databases have no `block_heights_view` to refresh.

Two background sweeps cover the most recent `FINALITY_RECENT_HEIGHTS` indexed
heights (default 64) and the older history independently. The history sweep walks
each historical range newest-first. Each sweep checks up to 16 hashes per batch and
pauses between batches. The finalized tip bounds the upper end of the range, but a
sibling below that tip can still need promotion. Each historical pass covers up to
512 heights and checkpoints the next window in PostgreSQL. After reaching genesis
it starts again at the recent-window boundary. The sweep state is published in
`block_finality_status` and `block_finality_history_status` and appears under
`block_finality` in `/status`. Metrics:
`indexer_block_finality_verdicts_total{verdict}` and
`indexer_block_finality_promotions_total`.

## Historical backfill

To audit or repair an existing database using the configured observer, run the
following commands from the matching Compose project:

```sh
docker compose run --rm --no-deps indexer python -m src.backfill_block_finality --dry-run
docker compose run --rm --no-deps indexer python -m src.backfill_block_finality
```

Each command makes one ascending pass through the highest stored height at
startup. Use inclusive `--from-height` and `--to-height` to limit the range and
`--batch-size` to set the maximum hashes per commit (default 16). The summary
line is:

```text
checked=N confirmed=N updated=N unfinalized=N unavailable=N unknown=N
```

`checked` counts hashes queried, `confirmed` counts positive verdicts, `updated`
counts rows actually promoted, `unfinalized` counts negative verdicts for hashes
known to the observer, `unknown` counts hashes the observer explicitly reports
missing, and `unavailable` counts failed or inconclusive reads. Only
`unavailable > 0` gives a nonzero exit code; a negative verdict is not an error.
A read error leaves that hash eligible for a later run, and completed batches are
committed independently. An interrupted command can be rerun alongside the
worker. Both update only rows still marked unfinalized. An unknown verdict leaves
the stored status intact. Use an observer retaining that DAG to verify it. The
backfill reads and writes block finality without moving the sync cursor or
replaying deploys.

## Retention-swept observers

The observer can delete block bodies while the height map of the DAG still names
them. `getBlocksByHeights` reports those hashes only when the query opts in with
`include_missing`, as node PR
[#1097](https://github.com/F1R3FLY-io/f1r3node-rust/pull/1097) defines:

- `pruned`: the retention sweep has advanced past the height. The body is
  permanently gone on that observer.
- `unavailable`: the body is missing but the sweep has not reached the height.
  A retry may succeed.

The indexer requests the opt-in and applies one coverage rule per height:

1. A height is covered when every hash the observer reported for it was either
   indexed or permanently pruned there.
2. Any `unavailable` hash, failed write or unclassified gap keeps the height
   uncovered; the cursor stays below it and the batch is retried.
3. An observer that ignores the opt-in (before #1097) answers with served blocks
   only, and the cursor keeps the older behaviour: it never advances past a
   height it cannot see.
4. A fully pruned height may be passed. A height that mixes served and pruned
   siblings is covered by the served blocks; the pruned hash is still recorded.
5. A stored block whose ancestry crosses a pruned body is indexed normally but
   recorded as degraded with the missing parent hashes. Transfer reconciliation
   is not invented across the gap.

The ledger of pruned hashes, the highest reported prune floor and the degraded
blocks is bounded and stored in the `indexer_state` row `block_coverage`; it
survives restarts and is summarized by `GET /status` under `coverage`. The parent
of the lowest served block in a page lies outside the requested range, so an
unindexed parent that is not in the ledger is classified once through
`GET /api/block/{hash}`: only `410 block_pruned` is treated as permanent, and the
hash joins the ledger's `classified_hashes` list (that answer names no height) as
well as the block whose ancestry crosses it. A `503 block_unavailable` (or any
other answer) stays retryable. The live set of pruned hashes mirrors the ledger,
so trimming the row also bounds it.

### Requirements for a complete history

Body pruning is not reversible from this side, and a height the indexer never
reads becomes a permanent `pruned` gap. Choose one of two deliberate modes for
the observer that the indexer reads:

- **Archive observer.** Set `casper.enable-block-store-gc = false` on the node.
  Keep `enable-history-pruning` and the `enable-cold-gc-*` options off as well
  when historical blocks must produce replay-derived native transfers. This is
  the only mode that serves a complete history to an indexer started at any
  time.
- **Streaming observer.** Start the indexer at genesis, so block 0 still yields
  the genesis bonds and allocations, and keep it inside the observer's retention
  window. With the shipped node defaults the sweep deletes a finalized body once
  it sits more than `max-parent-depth` (25) +
  `mergeable-channels-gc-depth-buffer` (10) + `deploy-lifespan` (300) = 335
  heights below the lowest active validator's finalized view (the local LFB when
  every validator is current), and it runs on the
  `mergeable-channels-gc-interval` pass, every 5 minutes. Lag inside that margin
  loses nothing; a longer lag turns the missed heights into permanent `pruned`
  gaps.

A node restored from an approved block above genesis (`disable-lfs` is `false` by
default, so a new node joins at the last finalized state), or otherwise started
without the height history, cannot answer for heights below its restore point:
those heights are neither `pruned` nor `unavailable`, so a fresh indexer probes
the boundary and exits with an actionable error. Use an archive observer for
complete history, or use the suggested `START_FROM_BLOCK` to accept a partial
history without earlier allocations. The indexer never skips this gap
automatically.

Every 30 seconds the indexer samples the HTTP by-height envelope for the current
`pruneFloor`. The gauge `indexer_retention_margin_blocks` is the covered cursor
minus that floor. A value below `RETENTION_ALERT_BLOCKS` (default 50) raises a
separate alert once pruning has advanced. A negative margin means the cursor is
already behind the floor. An unavailable floor or cursor produces NaN. The
`observer_identity` object in `/status` retains the current and previous
network/shard/peer ID and the time of the last change. Reusing the same peer key
on the same network and shard cannot be detected from this identity alone.

Historical transfer extraction requires replay state. The indexer rejects a trace
HTTP 410, increments `indexer_replay_history_gone_total` and stops with the cursor
before the incomplete block. Resume against an archive observer with history
pruning and cold GC disabled. Other trace failures remain retryable.

## Ancestor recovery

Missing-parent recovery runs with a shared work budget per sync cycle
(`ANCESTOR_RECOVERY_STEPS`, default 64, minimum 1). A step visits one block: it
can discover missing parents, write a ready block, or skip a block already
committed. A block with unresolved parents generally needs a second visit. The
indexer checkpoints unfinished hashes, height bounds and traversal flags in
PostgreSQL and resumes them before the next height scan, including after a worker
restart. Block bodies and replay reports stay out of the checkpoint. The height
cursor advances only when the regular scan completes the height.

A child previously seen in a height scan is recovered by hash even if a later
range response omits it. A missing or invalid ancestor keeps the cursor pinned,
unless the observer reports that ancestor as permanently pruned. Parent checks
also apply with `ENABLE_ASI_TRANSFER_EXTRACTION=false`. This mode stores blocks,
deploys and parent edges without fetching transfer replay reports. With partial
history, the writer may look up a missing parent's height by hash during its
transaction to determine whether it predates `START_FROM_BLOCK`.

Inspect an unfinished recovery in the indexer database with:

```sql
SELECT value::jsonb AS recovery_path, updated_at FROM indexer_state
WHERE key = 'ancestor_recovery_path';
```

The first entry identifies the child and the last identifies the next block to
visit. Each entry contains the hash, exclusive upper height bound and a flag
indicating whether the parents were already scheduled. Restore access to the
missing data and the indexer retries automatically. If you need to discard the
saved walk and rescan from the durable cursor, stop the indexer writer, record
the path, run the following statement, then restart the writer:

```sql
DELETE FROM indexer_state WHERE key = 'ancestor_recovery_path';
```

Committed blocks and the height cursor are preserved. A rescan can rediscover the
same missing parent. A child omitted from subsequent scans can be missed after
its saved path is cleared.

Choose a budget using measured cycle duration, observer load and trace-worker
memory on representative blocks. Smaller budgets give other periodic work a turn
sooner. Larger budgets reduce the number of waits between cycles. A single
deploy report can dominate a cycle, so the step count alone cannot guarantee a
time or memory limit.

`START_FROM_BLOCK` is an initial-history boundary, not a command to discard the
existing cursor or reindex stored history.

## Pending deploys

A deploy waits only in the deploy buffer of the validator that received it.
Nodes do not gossip deploys, and an observer (read-only node) rejects them, so an
observer's buffer is always empty. `PENDING_DEPLOYS_NODES` lists the gRPC
addresses (`host:port`, comma-separated, IPv6 in brackets) of every validator
that clients send deploys to. With an empty list the feature is off: the indexer
deletes the `pending_deploys` rows and the `pending_deploys_status` state, and
explorers hide their pending view.

A separate task reads all listed validators every `PENDING_DEPLOYS_INTERVAL`
seconds (0.2 to 10 when enabled, default 1, independent of `SYNC_INTERVAL`), with
a `PENDING_DEPLOYS_TIMEOUT` (default 0.5 s, at most the configured interval) per
read. A deploy stays in a buffer only until its validator proposes, so a slower
read misses most deploys. The task merges the buffers by signature and writes
`pending_deploys` only when the merged set changes; `fetched_at` is the time the
indexer first saw the deploy. On each refresh, the poller drops any unreachable
validator's snapshot aged 30 seconds or more since its last successful read.
Signatures still present on another validator remain in the view. The
`indexer_state` row `pending_deploys_status` holds
`{"nodes", "reachable", "count", "total_available", "interval_ms"}` and is
updated on change and on a 10 s heartbeat. Its `updated_at` shows when the poller
last wrote status. When `reachable < nodes`, display the queue as partial: cached
entries may already have expired or been included. When `reachable == 0`, no
entries are confirmed by the current poll. `pending_deploys_total_available`
keeps the total before the per-node cap of 1000.

Metrics: `indexer_pending_deploys`, `indexer_pending_deploy_nodes_configured` and
`indexer_pending_deploy_nodes_reachable`. The counter
`indexer_pending_deploy_refresh_failures_total` increases for a refresh that fails
or reaches no validators. `indexer_pending_deploy_refresh_duration_seconds`
measures the last refresh, including database work. With Mattermost alerts
enabled, the poller signals an outage after `SYNC_STALL_THRESHOLD` consecutive
refreshes that fail or reach zero validators.

During rollout, set `PENDING_DEPLOYS_NODES` to every validator that accepts
deploys, verify that the indexer can read each external gRPC endpoint, and deploy
the explorer version that reads `pending_deploys_status` in the same rollout. An
empty list clears the pending view at startup.

## Alerts and configuration reloads

Mattermost alerts are disabled by default. Enabling `ALERTS_ENABLED` requires
`MATTERMOST_WEBHOOK_URL`; see the template for throttling and failure thresholds.
Never log or publish webhook values. Configuration is loaded at process startup.
After editing Compose environment values, recreate the affected service:

```bash
docker compose up -d --force-recreate indexer
# After code/protobuf/dependency changes:
docker compose up -d --build indexer
```

A plain `docker compose restart` does not replace the container's environment.

## Node profiles and acceptance evidence

### Classic exact-transfer compatibility and replay history

The historical `classic` profile requests `exactTransferAmounts=true` on every
full-block read, including finalized bonds and deploy lookup. It preserves the
legacy integer `amount`; use canonical signed `amountRaw` text whenever known.
Without `amountRaw`, legacy values convert directly to text except ambiguous `-1`,
which remains unknown. A malformed exact field also becomes `None`, with a warning
containing only its character count, and never falls back to the legacy amount.
The `uint256` profile uses field 6 directly and sends no exact-transfer flags.

Unknown compact amounts do not bypass replay processing. Non-genesis blocks with
deploys still require valid phase-marked reports before ledger writes and cursor
advancement. Old nodes can omit BigInt transfers from compact summaries; source
terms and compact summaries never replace execution-derived ledger movements.
Signed rejected requests retain every digit through persistence and later result
correlation, including values above Python's 4,300-digit conversion limit, without
changing that limit or rounding with the Decimal context. There is no size maximum:
the stored `requested_amount` stays canonical decimal text. The binary to decimal
conversion is subquadratic (about 0.8 s for 2,000,000 digits) and runs in a worker
process for values above 2^16 bits, so `/health` and metrics keep answering while
such a block is indexed. Later blocks compare the stored text and never convert it
back. Successful movements still require a positive uint256 amount.

### Acceptance evidence

Before release, validate a pinned fresh-state #881 observer with a funded wide
transfer through ingestion, SQL and GraphQL. Protocol fixtures and database tests
do not replace that live acceptance. Switching the profile does not migrate node
state, authorize a chain reset, or select the cost-accounting protocol.

Classic #896 acceptance must use its pinned historical node: compare the legacy
range error with the exact response for the same wide transfer. Current #881
acceptance uses the explicit `uint256` profile and migration 004 instead. Neither
fixture suite establishes funded acceptance against a running node. The separate
cost-accounting schema also requires its own selected source and reconciliation.
