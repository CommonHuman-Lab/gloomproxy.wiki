# Plugin Security

GloomProxy treats all plugin code as untrusted. The sandbox enforces strict isolation between plugins, between plugins and the worker process, and between unrelated scans. A plugin that crashes, hangs, leaks memory, or floods events cannot affect the rest of the system.

## Trust tiers

Trust is **platform-assigned**, never plugin-self-declared. Each worker maintains a `PluginTrustStore` configured by the operator via `WORKER_PLUGIN_TRUST`. A plugin's `manifest().trust_level` is informational only — it documents the tier the plugin was designed for but has no effect on enforcement. Plugins absent from the trust store receive `experimental` regardless of what they declare.

| Tier           | Timeout | Memory | Max findings | Events/s |
|----------------|---------|--------|--------------|----------|
| `core`         | 600s    | 1 GB   | 5 000        | 100      |
| `verified`     | 300s    | 512 MB | 2 000        | 50       |
| `community`    | 120s    | 256 MB | 500          | 10       |
| `experimental` | 60s     | 128 MB | 100          | 5        |

Limits are per-execution ceilings. Plugins can declare *lower* resource hints in their manifest via the `resources` key; they can never exceed what the assigned tier allows. If a plugin's self-declared level is higher than the assigned level, the supervisor logs a `plugin.trust_downgrade` audit event.

## Isolation modes

Select via `WORKER_ISOLATION_MODE`:

| Mode         | How                                                               | Crash isolation   | Memory limit              | Filesystem isolation              |
|--------------|-------------------------------------------------------------------|-------------------|---------------------------|-----------------------------------|
| `asyncio`    | In-process asyncio task                                           | Exception caught  | Advisory only             | None                              |
| `subprocess` | Child process via `asyncio.create_subprocess_exec`                | Process boundary  | `RLIMIT_AS` (hard)        | None                              |
| `container`  | Ephemeral Docker container (auto-removed)                         | Container exit    | Docker cgroups (hard)     | Read-only root + tmpfs `/tmp`     |

**asyncio** is the default. Lowest overhead; suitable when all installed plugins are trusted.

**subprocess** is recommended for workers that load community or experimental plugins. Each scan job spawns a fresh child process. `RLIMIT_AS` and `RLIMIT_CPU` are applied via `preexec_fn` before the child's Python runtime starts.

**container** provides the strongest isolation. Each scan runs in a minimal, short-lived Docker container. The container has no access to the worker filesystem, a capped network namespace, and is removed immediately on completion.

```bash
# Single-node with subprocess isolation:
WORKER_ISOLATION_MODE=subprocess docker compose up --build

# Cluster mode with container isolation:
WORKER_ISOLATION_MODE=container \
WORKER_CONTAINER_NETWORK=bridge \
docker compose --profile cluster up --build
```

## What the sandbox enforces in all modes

- **Execution timeout** — `asyncio.wait_for` cancels the scan coroutine at `limits.max_runtime`; teardown still runs
- **Health gate** — plugins with a crash rate > 50% over at least 3 runs are blocked from new executions until reset via the API
- **Event rate limiting** — token-bucket per plugin; excess events silently dropped and counted
- **Finding validation gateway** — every finding passes schema validation + content size checks + per-execution quota before reaching the event bus
- **Audit log** — every lifecycle event (started, completed, failed, timeout, rate-limit hit, finding rejected) is recorded with plugin name and job ID, queryable via the API

## Container image format

Build plugin images with the provided template:

```bash
# Build the stingxss container image:
docker build \
  --build-arg PLUGIN_PACKAGE=stingxss \
  --build-arg PLUGIN_NAME=stingxss \
  -t gloomproxy-plugin-stingxss:latest \
  -f worker/Dockerfile.plugin .
```

Images are named `gloomproxy-plugin-{scanner_name}:latest`. The container entry point is `python -m gloomproxy_worker.sandbox.runner_child`, which reads the assignment from stdin and writes findings + events to stdout as NDJSON. No inbound ports are required.

## Plugin health & audit API

| Method | Path                                     | Description                                           |
|--------|------------------------------------------|-------------------------------------------------------|
| GET    | `/api/plugins/health`                    | Runtime health records for all seen plugins           |
| GET    | `/api/plugins/health/{name}`             | Health detail for one plugin                          |
| POST   | `/api/plugins/health/{name}/reset`       | Clear crash counters (unblocks health-gated plugin)   |
| GET    | `/api/plugins/audit`                     | Query audit log (`?plugin_name=&job_id=&event_type=&limit=`) |
| GET    | `/api/plugins/audit/stats`               | Per-plugin event-type counters                        |
| GET    | `/api/plugins/gateway/stats`             | Finding gateway — accepted vs rejected per plugin     |
