# Python ASI Chain Indexer (legacy)

> **Legacy repository — no longer maintained.** New features, fixes and releases
> are in the Rust indexer:
> [asi-alliance/asi-chain-indexer](https://github.com/asi-alliance/asi-chain-indexer).
> Keep this repository only to run or repair an existing Python installation.

The indexer reads ASI Chain node gRPC and HTTP APIs, stores blocks and native-token
activity in PostgreSQL, and exposes data through Hasura GraphQL and an aiohttp API.
It uses SQLAlchemy ORM and asyncpg directly; no external node CLI is required.

This README describes the `main` branch. The files at your checked-out revision are
the configuration and dependency reference; an older image or a feature PR may
behave differently. Runtime versions and lock maintenance are in
[DEPENDENCIES.md](DEPENDENCIES.md).

## Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│ ASI Chain observer node                                      │
│ Blocks, deploys, validator observations and replay reports   │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       │ gRPC + HTTP (configured node ports)
                       ▼
┌──────────────────────────────────────────────────────────────┐
│ Node API client                                              │
│ gRPC block/deploy reads; HTTP validators and replay traces   │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       │ in-process calls
                       ▼
┌──────────────────────────────────────────────────────────────┐
│ Python indexer service                                       │
│ Block synchronization and deploy processing                  │
│ Native call/result correlation and successful transfers      │
│ Validator observations, network statistics and sync cursor   │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       │ asyncpg / SQLAlchemy
                       ▼
┌──────────────────────────────────────────────────────────────┐
│ PostgreSQL database                                          │
│ blocks, block_parents, deployments, pending_deploys          │
│ transfers, native_transfer_calls, native_transfer_results    │
│ validators, validator_bonds, block_validators                │
│ balance_states, network_stats, epoch_transitions             │
│ indexer_state                                                │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       │ tracked tables, views and SQL functions
                       ▼
┌──────────────────────────────────────────────────────────────┐
│ Hasura GraphQL engine                                        │
│ DAG relationships, exact-amount queries and live updates     │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       │ GraphQL over HTTP / WebSocket
                       ▼
┌──────────────────────────────────────────────────────────────┐
│ Client applications                                          │
│ Explorer, wallet and other consumers                         │
└──────────────────────────────────────────────────────────────┘
```

The service stores blocks by hash and keeps ordered parent edges, deploys,
validator observations, pending deploy snapshots, exact amounts, native call/result
history and a sync cursor. Successful native movements come from replay reports,
including calls completed by a later deploy; pending and rejected calls stay
separate from successful ledger totals. Hasura exposes relationships, SQL views and
live queries, and the metrics sidecar refreshes network metric buckets every three
minutes. The indexer also serves its own data, status and Prometheus endpoints on
port 9090; see [API and monitoring](#api-and-monitoring).

## Node compatibility and exact amounts

- Use a read-only observer with the gRPC service in [protos/](protos/), the HTTP
  APIs, retained replay state and phase-marked `/reporting/trace` responses for the
  standard SystemVault contract. Transfer extraction requires those reports:
  missing, mismatched or unsupported reports cause a retry, never a source-regex
  fallback. A reachable node alone does not prove compatibility.
- Raw token amounts are checked Python integers stored as uint256-range
  `NUMERIC(78,0)`; human-readable amounts are exact decimal strings. Keep
  `HASURA_GRAPHQL_STRINGIFY_NUMERIC_TYPES=true` and preserve strings in consumers.
- `NATIVE_TOKEN_DECIMALS` defaults to **18** for the ASI network. Set it explicitly
  to the chain's actual precision, including **8** for legacy eight-decimal chains.
  It must match node token metadata; startup checks the value. Changing it does not
  rescale stored rows or their recorded precision.
- The default wire profile is `uint256`. Legacy nodes need
  `NODE_PROTOCOL_PROFILE=classic` for both the build and the runtime. Rebuild the
  image or regenerate bindings when switching: a runtime override cannot change
  compiled bindings, and an environment/binding mismatch fails immediately. Select
  the profile by source revision, not by a guessed version or token precision. See
  [schema provenance](protos/README.md) and the
  [classic exact-transfer rules](docs/operations.md#classic-exact-transfer-compatibility-and-replay-history).
- Migration 004 widens included and pending `phlo_price` to checked
  `NUMERIC(78,0)`. Apply it once with writers stopped, then reload Hasura metadata
  so prices become `numeric` GraphQL strings; consumers with typed `bigint` price
  filters must adapt. Heights, timestamps, phlo limits and gas counts keep their
  bounded types.
- Validator refreshes read finalized stakes over gRPC independently of HTTP
  activity membership. Unavailable membership preserves existing statuses; stored
  validators missing from the finalized bond set become `inactive`. A failed read,
  or a finalized block without bonds, is not membership evidence and changes
  nothing until a later refresh reads a non-empty bond set.
- `python analyze_transfers.py` reads successful ledger transfers, including
  `genesis_mint` and `genesis_bond`, through Hasura (`HASURA_URL`, optional
  `HASURA_ADMIN_SECRET`) and reports exact totals and net flows from `amount_dust`
  and each row's `token_decimals`. Net flows exclude fees and are not wallet
  balance snapshots.

A pending deploy disappearing from a node buffer is not proof of successful
execution or finality. Block heights can have multiple DAG siblings; preserve every
block hash and ordered parent link. [DAG.md](DAG.md) is a dated research snapshot
whose branch-status table is historical, not a current feature inventory.

## Fresh local installation

These commands initialize a **new, disposable local installation**. Existing
installations must use the [upgrade procedure below](#existing-installations).
Prerequisites are Docker with Linux containers, Docker Compose, Bash and curl; the
Hasura setup script also uses standard Unix utilities. Containers need access to
their image/package repositories during builds and sidecar initialization.

```bash
git clone --branch main https://github.com/asi-alliance/asi-chain-indexer-python.git
cd asi-chain-indexer-python
cp .env.example .env
```

Edit `.env` before starting. `.env.example` and `.env.template` use the database
credentials of the local Compose file. For the unmodified local Compose file, use
this shape:

```dotenv
NODE_HOST=observer.example.org
GRPC_PORT=40401
HTTP_PORT=40403
DATABASE_URL=postgresql://indexer:indexer_pass@postgres:5432/asichain
HASURA_ADMIN_SECRET=replace-with-a-long-random-secret
HASURA_BASE=http://localhost:8080
NATIVE_TOKEN_DECIMALS=18
```

Replace the observer hostname and verify the node's actual host port mappings. The
node's standard external gRPC/HTTP container ports are 40401/40403; the indexer's
legacy Python defaults and `.env.example` still use 40452/40453, so set both ports
explicitly. Inside the indexer container, `localhost` refers to that container.

The checked-in Compose file is a local example: database credentials are also
hard-coded in PostgreSQL and Hasura settings, and host ports 5432/8080/9090 are
published. Before remote use, review credentials, bind addresses, firewall rules,
Hasura public permissions and console exposure together. Keep admin secrets and
Mattermost webhook URLs out of browser assets, Git and logs.

```bash
docker compose config --quiet
docker compose up -d --wait --wait-timeout 180 postgres hasura metrics-cron
bash scripts/full-init-hasura.sh
docker compose up -d --build indexer
docker compose ps
curl -fsS http://localhost:9090/status
```

PostgreSQL runs SQL migrations 000-008 only when initializing an empty volume. The
Hasura script changes metadata and permissions; use it for a fresh installation,
not as a read-only probe or a replacement for reviewing existing custom metadata.
[deploy.sh](deploy.sh) validates configuration before startup and prints the
selected wire profile and precision without printing required environment values;
avoid its destructive `--clean` option for retained data.

| Local service | Address / storage |
|---|---|
| Indexer HTTP API | `http://localhost:9090` |
| Hasura GraphQL | `http://localhost:8080/v1/graphql` |
| Hasura console | `http://localhost:8080/console` |
| PostgreSQL | host port `5432`; Compose service `postgres:5432` |
| PostgreSQL volume | `postgres18_data` mounted at `/var/lib/postgresql` |

The volume is scoped to the Compose project; PostgreSQL 18's default PGDATA here is
`/var/lib/postgresql/18/docker`. The metrics sidecar has no healthcheck, so
container startup is not proof of successful indexing or metric refresh.

### Public API benchmark

The public role exposes aggregates on `blocks`, `deployments`, `transfers`,
`pending_deploys`, `transaction_history_view` and `block_heights_view`; raw
native-transfer lifecycle aggregates stay hidden. Seeding and benchmark commands,
the measured 2026-11-27 results and the query plans are in
[docs/benchmarks/public-api.md](docs/benchmarks/public-api.md).

## Existing installations

Read [POSTGRES_UPGRADE.md](POSTGRES_UPGRADE.md) and the
[migration and history-repair guide](migrations/README.md) before rollout.

- Back up the actual database and Hasura metadata, stop writers and rehearse the
  upgrade. PostgreSQL 14 data requires dump/restore into a new PostgreSQL 18.6
  cluster; retain the old volume and matching images for rollback.
- If your legacy installation relied on the implicit `classic` profile, pin
  `NODE_PROTOCOL_PROFILE=classic` in `.env` **before rebuilding** and keep it set
  for runtime. Set `NATIVE_TOKEN_DECIMALS=8` explicitly for an eight-decimal chain;
  the defaults are now `uint256` and 18 decimals. For standalone Docker build with
  `--build-arg NODE_PROTOCOL_PROFILE=classic`; for local Python, set the profile
  before both generating bindings and running. Rebuilding or changing defaults
  does not rescale stored amounts.
- On an empty database, `python -m src.migrate upgrade` applies tracked revisions
  000-008. For an existing unversioned SQL schema, inspect its actual level, run
  `python -m src.migrate adopt --revision REVISION` once with that revision, then
  upgrade again. Compose restarts and SQLAlchemy `create_all()` do not upgrade an
  existing schema.
- Migration 008 backfills `block_heights` from existing blocks, but
  `blocks.block_size` stays `NULL` for rows indexed before the new code and not
  processed again; the Explorer shows `N/A` for those rows.
- Populated databases marked for native-transfer backfill must complete
  `python -m src.reindex_transfers` with writes stopped. Do not clear the repair
  flag manually; repair preserves blocks, the sync cursor and recorded precision.
- After migration 008, apply the reviewed public metadata with
  `scripts/full-init-hasura.sh` (or the equivalent Metadata API calls in the
  migration guide); `reload_metadata` alone does not track `block_heights_view` or
  grant `blocks_aggregate`. Then run
  `python scripts/backfill_deployment_actions.py --dsn "$DATABASE_URL"` once with
  writes stopped to classify historical deployments.
- Review and reload Hasura metadata, then validate consumer queries, subscriptions,
  exact balances, cursor progress and metrics before resuming access.

Do not use `docker compose down -v`, `deploy.sh --clean`, `make docker-reset` or
`python -m src.main --reset` as an upgrade procedure. They can delete data, and ORM
table recreation does not replace the SQL views, functions and triggers.

## Configuration

[.env.example](.env.example), [src/config.py](src/config.py) and
[docker-compose.yml](docker-compose.yml) define different layers: Python defaults,
environment values and the variables actually passed into containers. For example,
`BATCH_SIZE` defaults to 100 in Python and 50 in Compose and both templates, and
`.env.example` lists Python-only settings that Compose does not pass, such as
`MONITORING_PORT` and `DATABASE_POOL_TIMEOUT`.

Key settings: `NODE_HOST`, `GRPC_PORT`, `HTTP_PORT`, `NODE_TIMEOUT`,
`GRPC_MAX_RECEIVE_MESSAGE_BYTES`, `DATABASE_URL`, `DATABASE_POOL_SIZE`,
`SYNC_INTERVAL`, `BATCH_SIZE`, `START_FROM_BLOCK`, `FINALITY_RECENT_HEIGHTS`,
`BLOCK_PREFETCH`, `TRACE_WORKERS`, `NATIVE_TOKEN_DECIMALS`,
`ENABLE_ASI_TRANSFER_EXTRACTION`, `PENDING_DEPLOYS_NODES`, `READ_CACHE_ENABLED` and
`READ_CACHE_MAX_ENTRIES`.

Blocks are written one at a time in height order. While a block is written, the
details and replay trace of up to `BLOCK_PREFETCH` later blocks of the batch are
read (default 2; 0 reads each block after the previous write). `TRACE_WORKERS`
worker processes (default 2) parse the traces, lowest height first; a worker holds
a complete parsed trace in memory, about 0.6 GB for a 23 MB trace, so the container
memory limit must allow `TRACE_WORKERS` of these at a time. `ANCESTOR_RECOVERY_STEPS`
sets the per-cycle missing-parent work budget (default 64). Measured effects of both
settings are in [docs/performance.md](docs/performance.md).

## Operations

- **Block finality.** Each stored `unfinalized` hash is checked with the observer's
  `isFinalized` method; only a positive verdict promotes it, and siblings at one
  height finalize independently. Recent and historical sweeps publish their state
  under `block_finality` in `/status`. Audit or repair an existing database with
  `python -m src.backfill_block_finality` (`--dry-run` first); it never moves the
  sync cursor or replays deploys.
- **Retention-swept observers.** An observer can delete block bodies that the DAG
  still names. Heights it reports as `pruned` are passed and recorded; any
  `unavailable` height keeps the cursor pinned and the batch is retried. For
  complete history, read an archive observer (`casper.enable-block-store-gc =
  false`, history pruning and cold GC off) or keep a streaming indexer inside the
  retention window. A trace HTTP 410 stops the indexer before the incomplete block.
- **Ancestor recovery.** Missing-parent recovery uses `ANCESTOR_RECOVERY_STEPS`
  (default 64) per sync cycle, checkpoints its walk in PostgreSQL and resumes it
  after a restart. `START_FROM_BLOCK` is an initial-history boundary, not a command
  to discard the cursor or reindex stored history.
- **Pending deploys.** `PENDING_DEPLOYS_NODES` lists validator gRPC addresses;
  deploys wait only in the buffer of the validator that received them, so an
  observer's own buffer is always empty. An empty list disables the feature and
  clears the pending view. Set every validator that accepts deploys and verify each
  endpoint is readable.
- **Configuration reloads.** Configuration is read at process startup. Recreate the
  container after editing Compose environment values; `docker compose restart` does
  not replace its environment. Mattermost alerts are off by default and require
  `MATTERMOST_WEBHOOK_URL` when `ALERTS_ENABLED` is set.

Sweep parameters, the coverage ledger, complete-history requirements, recovery SQL,
pending-deploy metrics and alert thresholds are in the
[operations guide](docs/operations.md).

## API and monitoring

| Endpoint | Behavior |
|---|---|
| `GET /health` | Basic HTTP-process response; does not check dependencies or sync progress |
| `GET /readiness` (alias `/ready`) | Checks a database query and a last-finalized-block read; returns 200 or 503 |
| `GET /status` | Database/cursor statistics, the last node observation of the sync loop, and the `coverage` summary of permanently pruned bodies |
| `GET /metrics` | Prometheus exposition; sync lag uses the last finalized height the sync loop observed |
| `GET /api/blocks`, `/api/blocks/{block_number}`, `/api/blocks/search` | Block reads/search; a height is not a unique DAG identity |
| `GET /api/deployments`, `/api/deployments/{deploy_id}`, `/api/deployments/search` | Deploy reads/search |
| `GET /api/transfers`, `/api/address/{address}/transfers` | Successful ledger movements |
| `GET /api/address/{address}` | [Exact spendable balance and finalized block](API.md#get-apiaddressaddress). Requires a read-only observer at `NODE_HOST`. |
| `GET /api/validators`, `/api/stats/network` | Stored validator/network data |

Routes are defined in [src/monitoring.py](src/monitoring.py); there is no indexer
`/api/epochs` route. Migration 003 defines the read-only `native_transfer_lifecycle`
SQL view with initiation/completion references and pending, completed, rejected or
coalesced outcomes; `full-init-hasura.sh` tracks it with public read access (no
aggregations) and its relationships. The raw call, result and alias tables stay
untracked, and the older `scripts/configure-hasura.py` has hard-coded
connection/secret values, so do not run it unchanged. Count movements from the
transfer ledger, not lifecycle-row counts.

Metrics include `indexer_blocks_indexed_total`,
`indexer_deployments_indexed_total`, `indexer_transfers_extracted_total`,
`indexer_sync_lag_blocks`, `indexer_last_block_height`,
`indexer_sync_duration_seconds`, `indexer_node_request_duration_seconds{request}`,
`indexer_block_stage_duration_seconds{stage}`,
`indexer_event_loop_lag_seconds`, `indexer_http_request_duration_seconds`,
`indexer_pruned_block_hashes_total`, `indexer_pruned_degraded_blocks_total`,
`indexer_prune_floor_height`, `indexer_retention_margin_blocks` and the
`indexer_read_cache_*` family.

Health, readiness or metrics success alone does not prove continuing finalization;
compare fresh observations over time. Only `/readiness` queries the node on each
request: `/status` and `/metrics` reuse the last finalized height the sync loop
observed. `indexer_node_reachable` is 0 before the first successful sync-loop read
and after a failed read, and `indexer_sync_lag_blocks` is then NaN rather than a
stale zero. Alert on the age of
`indexer_chain_tip_observed_timestamp_seconds`, for example
`time() - indexer_chain_tip_observed_timestamp_seconds > 120`.

The read cache and the measured latency and throughput figures are in
[docs/performance.md](docs/performance.md).

## Development and validation

Use CPython 3.15.2 on Linux, or the Docker targets. With a matching interpreter:

```bash
python3.15 -m venv .venv
. .venv/bin/activate
python -m pip install --require-hashes -r requirements-dev.lock
make protos PYTHON=python
python -W error::DeprecationWarning -m pytest tests/ -m "not integration" --strict-markers
python -m pip check
```

The generated `src/grpc_stubs/` directory is ignored. Regenerate it with the locked
generator after protobuf changes; do not hand-edit generated files. To run the same
unit suite in the test image:

```bash
docker build --target test -t asi-indexer-tests:local .
docker run --rm asi-indexer-tests:local python -W error::DeprecationWarning -m pytest tests/ -m "not integration" --strict-markers
```

Tests marked `integration` require disposable services. Supply `TEST_DATABASE_URL`
with CREATEDB permission, plus `TEST_HASURA_URL` and `TEST_HASURA_ADMIN_SECRET` for
an initialized Hasura test stack. Some tests create/drop a random database; Hasura
tests also write fixtures into the configured source database. Never point these
settings at retained application data.

[Database CI](.github/workflows/database-compatibility.yml) is the reference for
production/test builds, dependency isolation, metadata initialization, the full
suite, SQL amount assertions and metrics-client checks.
[Unit CI](.github/workflows/tests.yml) generates bindings and coverage. A run
without external settings can skip integration tests; inspect skips before claiming
full validation. Black, Flake8 and mypy are available as development tools;
repository-wide findings are not currently CI gates.

For diagnostics, start with `docker compose ps`, bounded service logs and the
response bodies from status/readiness. For schema failures, identify the applied
migration and use the migration guide; rerunning migration 000 or deleting a volume
is not a repair. Existing documentation does not establish current performance:
measure the selected node, data set and source revision before sizing a deployment.

## Source map

| Area | Files |
|---|---|
| Node reads and synchronization | [grpc_node_client.py](src/grpc_node_client.py), [block_indexer.py](src/block_indexer.py) |
| Exact amounts and native execution | [amounts.py](src/amounts.py), [transfer_reports.py](src/transfer_reports.py), [native_transfers.py](src/native_transfers.py) |
| ORM, SQL and history repair | [models.py](src/models.py), [database.py](src/database.py), [migrations/](migrations/), [reindex_transfers.py](src/reindex_transfers.py) |
| Service and observability | [main.py](src/main.py), [monitoring.py](src/monitoring.py), [alerts.py](src/alerts.py), [config.py](src/config.py) |
| Operations and performance | [docs/operations.md](docs/operations.md), [docs/performance.md](docs/performance.md) |
| Contributor instructions | [AGENTS.md](AGENTS.md) |

Protocol/SQL/configuration files and the implementation at the selected revision
take precedence over older architecture/API guides. Licensed under
[Apache 2.0](LICENSE).
