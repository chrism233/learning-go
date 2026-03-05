# Exercise 08: Kafka Producer/Consumer in Go

## Learning Objectives
- Use `segmentio/kafka-go` for Kafka integration
- Build a producer with retry logic
- Build a consumer with consumer group management
- Compare with the Python Kafka exercise

## Tasks

### 1. Start from the existing example
The Kafka Exercise 01 already has Go implementations:
```
kafka/exercises/01-message-channel/producer-go/
kafka/exercises/01-message-channel/consumer-go/
```

### 2. Extend the producer
- Add configurable batch size and linger time
- Implement a message key strategy for partitioning
- Add Prometheus metrics for messages sent/failed

### 3. Extend the consumer
- Graceful shutdown with `context.Context`
- Offset management (manual commit)
- Consumer lag monitoring
- Error handling with retry

### 4. Run side-by-side
Deploy Go producer → Python consumer (and vice versa) to prove interoperability.

## Success Criteria
- [ ] Producer sends to Kafka with retry logic
- [ ] Consumer processes with manual offset commits
- [ ] Graceful shutdown on SIGTERM
- [ ] Interoperable with Python producer/consumer
