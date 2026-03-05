# Learning Roadmap: Go for Cloud-Native & Systems Programming

## Your Learning Journey

This roadmap takes you from Go basics to building production cloud-native services and Kubernetes operators. Go is the language behind Kubernetes, Docker, Prometheus, Terraform, and most cloud infrastructure — knowing it unlocks staff-level contributions to the tools your platform depends on.

## Why Go?

- **Cloud-native lingua franca**: Kubernetes, Docker, Prometheus, Istio, ArgoCD — all Go
- **Simple & productive**: Learn the whole language in a weekend, master it in months
- **Concurrency built-in**: Goroutines + channels make concurrent code easy to reason about
- **Single binary deployment**: `go build` → one file, no runtime, `scratch` Docker images (~10MB)
- **Fast compilation**: Edit-compile-run cycle feels like an interpreted language
- **Excellent tooling**: `go fmt`, `go vet`, `go test`, `go doc` — all built in

## Prerequisites (Week 0)

### Knowledge
- [ ] Comfortable in at least one language (Python, JavaScript, etc.)
- [ ] Basic Docker knowledge (images, containers)
- [ ] Basic Kubernetes concepts (from Kafka exercises)
- [ ] Git basics

### Environment Setup
- [ ] Install Go 1.22+ (`go version` to verify)
- [ ] Install VS Code + Go extension
- [ ] Docker Desktop running
- [ ] Kubernetes cluster available (minikube/kind/Docker Desktop)

**Time**: 1-2 hours

## Phase 1: Go Fundamentals (Week 1-2)

### Goal
Write idiomatic Go code. Understand the type system, error handling, and project structure.

### Exercises
1. **Exercise 01: Hello Go + Project Structure**
   - Go modules (`go mod init`)
   - Packages, imports, visibility (uppercase = public)
   - `fmt`, `os`, `strings` standard library
   - `go run`, `go build`, `go fmt`
   - **Time**: 2 hours

2. **Exercise 02: Types, Structs & Interfaces**
   - Basic types, zero values, type inference (`:=`)
   - Structs and methods (value vs pointer receivers)
   - Interfaces (implicit implementation!)
   - `json` struct tags for serialization
   - **Compare**: Python classes vs Go structs
   - **Time**: 3-4 hours

3. **Exercise 03: Error Handling**
   - `error` interface, `errors.New`, `fmt.Errorf`
   - The `if err != nil` pattern (embrace it)
   - `errors.Is`, `errors.As` for wrapping
   - No exceptions — errors are values
   - **Compare**: Python try/except vs Go explicit errors
   - **Time**: 2-3 hours

4. **Exercise 04: Slices, Maps & Standard Library**
   - Arrays vs slices (slices are references to arrays)
   - Maps (like Python dicts)
   - `sort`, `strings`, `strconv`, `io`, `bufio`
   - Range loops, multiple return values
   - **Time**: 3 hours

5. **Exercise 05: Testing in Go**
   - `testing` package (`go test ./...`)
   - Table-driven tests (Go's signature pattern)
   - `t.Run` subtests, `t.Parallel()`
   - Benchmarks with `testing.B`
   - Test coverage: `go test -cover`
   - **Time**: 3 hours

### Book Reading
- **The Go Programming Language** Ch 1-5 (or Go Tour: https://go.dev/tour/)

### Checkpoint
- [ ] Can create and build Go modules
- [ ] Understand structs, interfaces, methods
- [ ] Comfortable with error handling idiom
- [ ] Can write and run tests
- [ ] Code passes `go vet` and `go fmt`

**Total Time**: 13-15 hours

## Phase 2: Concurrency & Networking (Week 3-4)

### Goal
Master goroutines, channels, and build HTTP services.

### Exercises
6. **Exercise 06: Goroutines & Channels**
   - `go` keyword to launch goroutines
   - Channels: unbuffered vs buffered
   - `select` statement for multiplexing
   - `sync.WaitGroup` for coordination
   - **Pattern**: Fan-out/fan-in
   - **Time**: 4-5 hours

7. **Exercise 07: HTTP Server & REST API**
   - `net/http` standard library
   - Router, handlers, middleware pattern
   - JSON encoding/decoding
   - Build a simple CRUD API (no framework needed!)
   - **Compare**: Go stdlib vs Python Flask/FastAPI
   - **Time**: 4-5 hours

8. **Exercise 08: Kafka Producer/Consumer in Go**
   - Use `segmentio/kafka-go` library
   - Port the Kafka Exercise 01 pattern (already in `kafka/exercises/01-message-channel/producer-go/`)
   - Extend with consumer groups and error handling
   - **Time**: 3-4 hours

9. **Exercise 09: Database Access**
   - `database/sql` standard library
   - PostgreSQL with `pgx` driver
   - Connection pooling, context-aware queries
   - Prepared statements, transactions
   - **Time**: 3-4 hours

10. **Exercise 10: Docker Multi-Stage Builds**
    - Multi-stage Dockerfile for Go
    - Build on `golang:1.22-alpine`, run on `scratch`
    - Compare image sizes: Python vs Go vs Rust
    - Docker Compose for local dev (app + Kafka + Postgres)
    - **Time**: 2-3 hours

### Book Reading
- **The Go Programming Language** Ch 8-9 (Goroutines & Channels)
- **Concurrency in Go** by Katherine Cox-Buday (optional deep dive)

### Checkpoint
- [ ] Can write concurrent code with goroutines/channels
- [ ] Built a REST API from scratch
- [ ] Kafka integration working
- [ ] Database CRUD operations working
- [ ] Docker image < 15MB from scratch

**Total Time**: 16-21 hours

## Phase 3: Production Go (Week 5-7)

### Goal
Write production-quality Go: gRPC, observability, advanced patterns.

### Exercises
11. **Exercise 11: gRPC Services**
    - Protocol Buffers (`.proto` files)
    - `protoc` code generation
    - Unary, server-streaming, client-streaming, bidirectional
    - gRPC vs REST: when to use each
    - **Time**: 5-6 hours

12. **Exercise 12: Observability in Go**
    - Structured logging with `slog` (Go 1.21+)
    - Prometheus metrics (`prometheus/client_golang`)
    - OpenTelemetry tracing
    - Health checks (`/healthz`, `/readyz`)
    - **Time**: 4-5 hours

13. **Exercise 13: Advanced Concurrency Patterns**
    - Context propagation (`context.Context`)
    - Worker pools
    - Rate limiting with `time.Ticker` and `golang.org/x/time/rate`
    - Circuit breaker pattern
    - Graceful shutdown
    - **Time**: 5-6 hours

14. **Exercise 14: Building a CLI Tool**
    - `cobra` library (same framework as kubectl, docker, helm)
    - Flags, subcommands, configuration
    - Build a `kubectl` plugin or Kafka admin tool
    - Distribute as single binary
    - **Time**: 4-5 hours

### Book Reading
- **Go in Practice** (relevant chapters)
- **Cloud Native Go** by Matthew Titmus

### Checkpoint
- [ ] Can build and consume gRPC services
- [ ] Applications are observable (logs, metrics, traces)
- [ ] Comfortable with context propagation
- [ ] Built a useful CLI tool
- [ ] Understand when to use Go vs Python

**Total Time**: 18-22 hours

## Phase 4: Kubernetes & Cloud-Native Go (Week 8-10)

### Goal
Contribute to the Kubernetes ecosystem. Build operators and controllers.

### Exercises
15. **Exercise 15: Kubernetes Client-Go**
    - `client-go` library basics
    - List, watch, create, update resources
    - Informers and shared informer factory
    - **Time**: 5-6 hours

16. **Exercise 16: Build a Kubernetes Operator**
    - Kubebuilder framework
    - Custom Resource Definitions (CRDs)
    - Reconciliation loop
    - Build a simple operator (e.g., auto-restart pods, manage Kafka topics)
    - **Time**: 8-10 hours

17. **Exercise 17: Complete Microservice**
    - Build a production-grade Go microservice combining:
      - gRPC + REST gateway
      - PostgreSQL + Redis
      - Kafka integration
      - Prometheus metrics + structured logging
      - Kubernetes deployment + HPA
      - Integration tests
    - **Time**: 10-12 hours

### Book Reading
- **Programming Kubernetes** by Hausenblas & Schimanski

### Checkpoint
- [ ] Can interact with Kubernetes API programmatically
- [ ] Built a working Kubernetes operator
- [ ] Complete microservice deployed and monitored
- [ ] Portfolio-ready Go project

**Total Time**: 23-28 hours

## Total Learning Time

| Phase | Hours | Weeks |
|-------|-------|-------|
| Prerequisites | 1-2 | 0 |
| Phase 1: Fundamentals | 13-15 | 2 |
| Phase 2: Concurrency & Networking | 16-21 | 2 |
| Phase 3: Production Go | 18-22 | 3 |
| Phase 4: Kubernetes & Cloud-Native | 23-28 | 3 |
| **Total** | **71-88** | **10-12** |

## Key Go Idioms to Internalize

### 1. Accept Interfaces, Return Structs
```go
// Good: function accepts an interface
func Process(r io.Reader) error { ... }

// Good: function returns a concrete type
func NewServer(addr string) *Server { ... }
```

### 2. Table-Driven Tests
```go
tests := []struct {
    name     string
    input    string
    expected int
}{
    {"empty", "", 0},
    {"single", "a", 1},
}
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        got := Len(tt.input)
        if got != tt.expected {
            t.Errorf("Len(%q) = %d, want %d", tt.input, got, tt.expected)
        }
    })
}
```

### 3. Error Wrapping
```go
if err != nil {
    return fmt.Errorf("failed to connect to database: %w", err)
}
```

### 4. Goroutine + Channel Pattern
```go
results := make(chan Result)
for _, url := range urls {
    go func(u string) {
        results <- fetch(u)
    }(url)
}
```

## Recommended Resources

### Books
1. **The Go Programming Language** - Donovan & Kernighan (the Go "bible")
2. **Concurrency in Go** - Katherine Cox-Buday
3. **Cloud Native Go** - Matthew Titmus
4. **Programming Kubernetes** - Hausenblas & Schimanski

### Online
- [Go Tour](https://go.dev/tour/) - Interactive fundamentals
- [Go by Example](https://gobyexample.com/) - Quick reference
- [Effective Go](https://go.dev/doc/effective_go) - Official style guide
- [Go Proverbs](https://go-proverbs.github.io/) - Philosophy

### Practice
- [Exercism Go Track](https://exercism.org/tracks/go) - Mentored exercises
- [Gophercises](https://gophercises.com/) - Project-based learning

## Connection to Other Learning Paths

| When you finish... | You can... |
|---|---|
| Kafka exercises (Python) | Rewrite them in Go for comparison |
| Go Phase 2 (HTTP + Kafka) | Build the Kafka complete project in Go |
| Go Phase 3 (gRPC) | Use with `grpc/` learning path |
| Go Phase 4 (K8s operator) | Build operators for your Kafka/Redis setups |
| Performance engineering | Profile Go vs Python vs Rust side-by-side |

## Getting Started

```bash
# 1. Verify Go installation
go version

# 2. Start the first exercise
cd go/exercises/01-hello-go
code README.md

# 3. Or try the Kafka Go example right away
cd kafka/exercises/01-message-channel/producer-go
go mod tidy
docker build -t order-producer-go:latest .
```

Happy coding! Go is delightfully simple once it clicks.
