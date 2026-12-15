# Read cache and block throughput

Measured behavior of the Python indexer for the read cache and for block
ingestion. The Python indexer is legacy; new deployments should use the
[Rust indexer](https://github.com/asi-alliance/asi-chain-indexer-rust). Treat the
numbers as measurements of the recorded revisions, not as guarantees for another
node, data set or host.

## Read cache

The indexer keeps an in-process read-through cache for three read paths: the
`blocks`, `deployments` and `transfers` counts of `GET /status`,
`GET /api/transfers` and `GET /api/address/{address}/transfers`. The cursor, the
validator count and all other endpoints are read live. `/health` and `/readiness`
are never cached.

- Every block that the indexer processes drops all entries, right after the
  transaction that writes its blocks, deployments and transfers commits. This
  includes a backfill below the cursor. A detected reorg also drops all entries.
  There is no TTL.
- A read that overlaps a block commit is returned but not stored.
- At most `READ_CACHE_MAX_ENTRIES` results (default 256) are kept; the least
  recently used result is dropped first. A transfer page holds at most 100 rows.
- A cache failure falls back to a direct query. It never causes an error response.
- Set `READ_CACHE_ENABLED=false` to turn the cache off without a code change.
- The cache does not survive a restart and is not shared between replicas. Run
  `python -m src.reindex_transfers` only with indexer writes stopped; the
  restarted indexer starts with an empty cache.

Metrics: `indexer_read_cache_hits_total{endpoint}`,
`indexer_read_cache_misses_total{endpoint}`,
`indexer_read_cache_evictions_total{reason}`,
`indexer_read_cache_errors_total{endpoint}`, `indexer_read_cache_entries` and
`indexer_read_cache_enabled`.

Latency target: p95 of 50 ms or less for `/status`, `/api/transfers` and
`/api/address/{address}/transfers`. A local measurement used PostgreSQL 18.6 with
200,000 blocks, 1,000,000 deployments and 1,000,000 transfers. Each endpoint
received 10 requests per second for 30 s, and a block was committed every 5 s.

| Endpoint | p95 without cache | p95 with cache |
|---|---|---|
| `/status` | 62.4 ms | 3.9 ms |
| `/api/transfers?page=1&limit=20` | 39.4 ms | 1.8 ms |
| `/api/address/{address}/transfers?page=1&limit=20` | 28.5 ms | 1.4 ms |

A cache miss costs the same as an uncached read. When more than 5% of the
requests for a key are misses, the p95 is the uncached latency. For example, with
a block every second at the same request rate, the cached p95 was 72.2 ms,
34.2 ms and 21.1 ms.

A second measurement used live F1R3node test networks: node `dev` at `9d4425179`
(includes the #881 uint256 schema), three validators and an observer, heartbeat
check intervals of 1 s and 3 s, and native transfers about six times per second.
The indexer read the observer, and its cache was on. Each endpoint received 10
requests per second for 30 min. The client measured the p95:

| Heartbeat (indexed blocks per minute) | Endpoint | Trace parsed on the event loop | Trace parsed in a worker process |
|---|---|---|---|
| 1 s (37) | `/status` | 562 ms | 8.1 ms |
| 1 s (37) | `/api/transfers?page=1&limit=20` | 491 ms | 5.9 ms |
| 1 s (37) | `/api/address/{address}/transfers?page=1&limit=20` | 490 ms | 6.7 ms |
| 3 s (12) | `/status` | 745 ms | 11.0 ms |
| 3 s (12) | `/api/transfers?page=1&limit=20` | 1154 ms | 10.7 ms |
| 3 s (12) | `/api/address/{address}/transfers?page=1&limit=20` | 1153 ms | 12.6 ms |

The node returns the replay trace of a block as one JSON document: 23 MB for a
block with five transfers. Parsing it took about 0.6 s. While the event loop
parsed a trace, every request waited, also a cache hit. The cache hit ratio was
91–98% in both columns, and turning the cache off did not change the p95 of the
first column. The indexer now parses the trace and extracts its events in a
worker process. The tables held about 20,000 transfers, so this measurement shows
the effect of a live block rate and replay traces; the synthetic measurement
above shows the effect of table size.

This was a 30 min window on test networks, not one week on a deployment. In that
window, the client-side p95 of all three endpoints met the 50 ms target. A low p95
does not show that the index is current; check `indexer_sync_lag_blocks`.

## Block throughput

The indexer reads the replay trace of every block that has deployments. A block
with five native transfers has a trace of about 23 MB. One measurement used a live
F1R3node test network: node `dev` at `9d4425179`, three validators and an observer
(8 CPU, the testbed default of 2 Tokio worker threads), a 1 s heartbeat and native
transfers about six times per second. The chain produced about 70 blocks per
minute. The indexer read the observer, and an API client sent 10 requests per
second to each of `/status`, `/api/transfers` and
`/api/address/{address}/transfers`.

Stage times per block with `BLOCK_PREFETCH=0`, from
`indexer_block_stage_duration_seconds`:

| Stage | Mean |
|---|---|
| `details` | 0.08 s |
| `trace_fetch` | 0.55 s |
| `trace_parse` | 0.68 s |
| `write` | 0.11 s |
| `validators` | 0.003 s |

This `trace_parse` value was measured before the `trace_queue` stage existed. It
has no wait for a worker, because `BLOCK_PREFETCH=0` parses one trace at a time,
but it includes the transfer of the trace to the worker process.

| Setting | Indexed blocks per minute |
|---|---|
| `BLOCK_PREFETCH=0` (one block at a time) | 40 |
| `BLOCK_PREFETCH=2`, `TRACE_WORKERS=2` (defaults) | 60 |

With the defaults, the stage that limits the rate is `trace_fetch`. With one
request at a time, the observer returned a trace in 0.55 s on average. With three
requests at a time, each took 1.6 s, that is, about one trace per second in total.
For the first hour, three indexers with different settings read the same observer.
In that hour, `BLOCK_PREFETCH=4` with `TRACE_WORKERS=3` did not index more blocks
than the defaults. For the last 25 min, the indexer with the defaults read the
observer alone and indexed 59 blocks per minute. So the observer sets the
supported rate: on this observer, about 60 blocks per minute with five transfers
each. At 70 blocks per minute the indexer lag grew by about 5 heights per minute.
A slower chain, or blocks with fewer transfers, stays within this rate.

During the measurement, 99% of the `indexer_event_loop_lag_seconds` samples were
below 50 ms and none was above 250 ms. The client-side p95 of the three endpoints
was 6–18 ms. A trace worker reached a peak of about 0.6 GB of memory for a 23 MB
trace.
