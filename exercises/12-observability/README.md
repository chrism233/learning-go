# Exercise 12: Observability in Go

## Learning Objectives
- Structured logging with `slog` (Go 1.21+)
- Prometheus metrics with `prometheus/client_golang`
- OpenTelemetry tracing
- Health check endpoints

## Tasks

### 1. Structured logging
```go
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Info("order processed",
    slog.String("orderId", order.ID),
    slog.Float64("total", order.Total()),
)
```

### 2. Prometheus metrics
- Counter: orders_processed_total
- Histogram: order_processing_duration_seconds
- Gauge: orders_pending
- Expose on `/metrics`

### 3. Health checks
- `/healthz` — liveness (is the process alive?)
- `/readyz` — readiness (can it serve traffic? DB connected?)

### 4. Combine with Kafka consumer
Add metrics and tracing to the Kafka consumer from exercise 08.

## Success Criteria
- [ ] JSON structured logs with context fields
- [ ] Prometheus metrics endpoint working
- [ ] Health check endpoints returning correct status
- [ ] Grafana dashboard showing metrics
