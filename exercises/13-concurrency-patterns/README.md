# Exercise 13: Advanced Concurrency Patterns

## Learning Objectives
- Context propagation for cancellation and timeouts
- Worker pool pattern with bounded concurrency
- Rate limiting
- Circuit breaker pattern
- Graceful shutdown

## Tasks

### 1. Context propagation
```go
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
// Pass ctx to all downstream calls
result, err := processOrder(ctx, order)
```

### 2. Bounded worker pool
Process orders with a configurable number of workers, using a semaphore channel.

### 3. Rate limiter
Use `golang.org/x/time/rate` to limit API calls to external services.

### 4. Circuit breaker
Implement a circuit breaker that opens after N failures and resets after a cooldown.

### 5. Graceful shutdown
On SIGTERM:
1. Stop accepting new work
2. Finish in-flight requests (with timeout)
3. Close database connections
4. Close Kafka producer/consumer
5. Exit cleanly

## Success Criteria
- [ ] Context-aware operations with timeout
- [ ] Worker pool with configurable concurrency
- [ ] Rate limiter protecting external calls
- [ ] Circuit breaker with open/closed/half-open states
- [ ] Clean shutdown on SIGTERM
