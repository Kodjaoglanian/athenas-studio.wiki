# OpenTelemetry Observability

Athenas Studio exports three OpenTelemetry signals via OTLP gRPC, providing full observability for production deployments.

## Signals

| Signal | Description |
|--------|-------------|
| **Traces** | Distributed spans for inference requests, model loading, and API handlers |
| **Logs** | `tracing` events (info, warn, error) bridged to OTEL logs via `opentelemetry-appender-tracing` |
| **Metrics** | Request count, latency histograms, token throughput, error rates |

## W3C Trace Context (Dependency Topology)

The Athenas server extracts the `traceparent` HTTP header from incoming requests and creates server spans (`http.server.handle`) as children of the caller's trace. This enables observability platforms to infer service-to-service dependency edges.

### How It Works

1. An instrumented client (Python OTEL SDK, Java, Go, etc.) creates a client span and propagates the `traceparent` header
2. The Athenas `trace_context_middleware` extracts the header and parses it manually
3. A server span is created via `opentelemetry::global::tracer().start_with_context()`, inheriting the client's `trace_id` and `parent_span_id`
4. Both spans are exported via OTLP to the collector
5. The observability platform matches parent/child spans by `(trace_id, span_id)` and infers the dependency edge

### Manual `traceparent` Parsing

The `opentelemetry_sdk` 0.27 `TraceContextPropagator` rejects `trace_flags > 2` for version 0 (per its strict interpretation of the W3C spec). However, the Python OTEL SDK sends `trace_flags=03` (all bits set), which is valid per the spec — future flags may use bits beyond `0x01`.

To be permissive, Athenas parses the `traceparent` header manually in `trace_context.rs`, accepting any `trace_flags` value and masking to the `SAMPLED` bit (`0x01`).

## Resource Attributes

| Attribute | Source |
|-----------|--------|
| `service.name` | `service_name` config (default: `athenas-studio`) |
| `service.version` | Crate version |
| `host.name` | System hostname |
| `service.instance.id` | `hostname:PID` (auto) or `service_instance_id` config |
| `service.namespace` | `service_namespace` config |
| `deployment.environment.name` | `environment` config |

## Configuration

```toml
[server.otel]
enabled = true
endpoint = "http://10.70.41.204:4317"  # OTLP gRPC collector
service_name = "athenas-studio s0062"
sample_ratio = 1.0              # 1.0 = all traces, 0.1 = 10% sampled
export_logs = true              # bridge tracing events to OTEL logs
export_metrics = true           # export metrics via OTLP
environment = "production"
service_namespace = "athenas-cluster"
```

| Field | Default | Description |
|-------|---------|-------------|
| `enabled` | `false` | Enable OTEL (traces always exported when enabled; logs/metrics controlled by their flags) |
| `endpoint` | `None` | OTLP gRPC endpoint (e.g. `http://localhost:4317`) |
| `service_name` | `athenas-studio` | Service name in resource attributes |
| `sample_ratio` | `1.0` | Trace sampling ratio (0.0 = none, 1.0 = all) |
| `export_logs` | `true` | Export `tracing` events as OTEL logs |
| `export_metrics` | `true` | Export metrics via OTLP |
| `service_namespace` | `None` | Service namespace (e.g. `production`, `staging`) |
| `environment` | `None` | Deployment environment name |
| `service_instance_id` | `None` | Auto-generated from `hostname:PID` if not set |

## TUI Configuration

The server panel (F4) provides a **TRACING** section with all OTEL fields:
- OpenTelemetry enable
- OTLP Endpoint
- Service Name
- Sample Ratio
- Export Logs (toggle)
- Export Metrics (toggle)
- Service Namespace
- Environment

All fields are editable (Enter to edit, Esc to cancel) or toggleable, and persist to `~/.athenas/config.toml`.

## Compatible Collectors

Any OTLP-compatible collector works:

| Collector | Type | Notes |
|-----------|------|-------|
| **Autopsy** | Local TUI | Recommended for homelab/dev — shows traces, logs, metrics, services, and dependencies in a terminal UI |
| **Jaeger** | Distributed tracing | Native OTLP ingestion |
| **Grafana Tempo** | Distributed tracing | Part of Grafana observability stack |
| **Grafana Loki** | Logs | Pairs with Tempo for traces+logs |
| **Grafana Mimir** | Metrics | Pairs with Tempo for traces+metrics |
| **Datadog Agent** | SaaS | OTLP ingestion endpoint |
| **OpenTelemetry Collector** | Standard | Pipeline configuration with processors/exporters |

## Architecture (Internal)

### `tracing_setup.rs`

Initializes all three OTEL providers:
- `SdkTracerProvider` with `OTLPSpanExporter` — registered globally via `set_tracer_provider()`
- `LoggerProvider` with `OTLPLogExporter` — bridged from `tracing` via `OpenTelemetryTracingBridge`
- `SdkMeterProvider` with `OTLPMetricExporter` — registered globally via `set_meter_provider()`

Builds a `Resource` with all semantic convention attributes. Registers the W3C `TraceContextPropagator` globally.

The `OtelGuards` struct holds the providers and must be kept alive for the duration of the server. On shutdown, `shutdown()` flushes pending exports.

### `trace_context.rs`

Axum middleware that:
1. Extracts `traceparent` header manually (permissive parsing)
2. Creates a server span via `opentelemetry::global::tracer().start_with_context()`
3. Sets HTTP attributes (`http.method`, `http.route`, `http.status_code`)
4. Ends the span on response completion (triggers batch export)

### Important Notes

- **`set_tracer_provider()` is required** — without it, `opentelemetry::global::tracer()` returns a noop tracer and middleware spans are never exported
- **Don't use the SDK `TraceContextPropagator` for extraction** — it rejects `trace_flags > 2`. Use the manual `parse_traceparent()` function
- **`tracing-opentelemetry`'s `set_parent()` does NOT update `trace_id`** — the trace_id is assigned in `on_new_span` before `set_parent()` is called. Use `tracer.start_with_context()` directly for spans that need to inherit a remote trace_id
