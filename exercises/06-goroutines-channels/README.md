# Exercise 06: Goroutines & Channels

## Learning Objectives
- Launch concurrent work with goroutines
- Communicate between goroutines using channels
- Use `select` for multiplexing and timeouts
- Coordinate with `sync.WaitGroup`

## Tasks

### 1. Fan-out: Parallel HTTP fetcher
Fetch 10 URLs concurrently using goroutines and collect results via a channel.

### 2. Fan-in: Order aggregator
Multiple goroutines generate orders; one goroutine collects and aggregates them.

### 3. Worker pool
Build a pool of N workers processing jobs from a shared channel.

### 4. Timeout with select
```go
select {
case result := <-ch:
    fmt.Println(result)
case <-time.After(5 * time.Second):
    fmt.Println("timeout!")
}
```

## Key Concepts
- `go func()` launches a goroutine (lightweight thread, ~2KB stack)
- Channels are typed pipes: `ch := make(chan Order)`
- Unbuffered channels synchronize; buffered channels decouple
- `select` is like a `switch` for channel operations
- **Don't communicate by sharing memory; share memory by communicating**

## Success Criteria
- [ ] Fan-out/fan-in pattern implemented
- [ ] Worker pool with configurable concurrency
- [ ] Timeout handling with `select`
- [ ] No goroutine leaks (verify with race detector)
