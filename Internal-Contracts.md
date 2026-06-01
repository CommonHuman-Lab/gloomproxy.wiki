# Internal Contracts

The `contracts/` module defines strict schemas for all inter-component communication. It operates alongside the lightweight in-process `EventBus` — the bus carries `Event` dataclasses internally; `EventEnvelope` is the authoritative wire form for cross-worker and external events.

## EventEnvelope

Every cross-worker event is wrapped in an `EventEnvelope`:

```python
from gloomproxy.contracts import emit_envelope

envelope = emit_envelope(
    event_type="finding.created",
    payload=finding.as_dict(),
    source_subsystem=SourceSubsystem.SCANNER,
)
# envelope.correlation_id propagated via ContextVar
# envelope.schema_version validated against registry
```

## Distributed tracing

Correlation context propagates automatically via `contextvars.ContextVar`. Cross-worker calls carry W3C `traceparent` / `tracestate` headers plus `x-gloom-correlation-id` and `x-gloom-causation-id`.

```python
from gloomproxy.contracts.tracing import correlation_scope

with correlation_scope() as ctx:
    headers = ctx.to_headers()
    # {"traceparent": "00-<trace_id>-<span_id>-01", "x-gloom-correlation-id": "..."}
```

## Schema validation

```python
from gloomproxy.contracts.validation import default_pipeline, strict_pipeline

# Soft mode: unknown types → GenericPayload, failures → DLQ (internal events)
result = default_pipeline.validate(raw_dict)

# Strict mode: raises ContractViolationError (orchestrator ↔ worker boundary)
envelope = strict_pipeline.validate_strict(raw_dict)
```

## Backward compatibility

Schema migrations are registered as pure functions and chained automatically for multi-hop upgrades (v1→v2→v3):

```python
from gloomproxy.contracts.compat import migration

@migration("finding.created", from_version="1.0", to_version="1.1")
def add_schema_version(payload: dict) -> dict:
    payload.setdefault("schema_version", "1.0")
    return payload
```
