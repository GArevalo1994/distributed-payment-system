# ADR-004: Standardize observability on OpenTelemetry + Prometheus + Grafana

## Status
Accepted

## Context
The system needs distributed tracing, service metrics, and actionable dashboards across synchronous and asynchronous flows.

## Decision
Instrument services with OpenTelemetry SDK/auto-instrumentation; export traces/metrics to collector. Use Prometheus for metrics scraping and Grafana for dashboards/alerts.

## Consequences
- Unified telemetry model across services.
- Extra deployment components (collector, prometheus, grafana).
- Requires strict correlation ID and trace propagation discipline.
