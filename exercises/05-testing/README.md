# Exercise 05: Testing in Go

## Learning Objectives
- Write tests with the `testing` package
- Master table-driven tests (Go's signature pattern)
- Use subtests, parallel tests, and benchmarks
- Measure test coverage

## Tasks

### 1. Unit tests for Order processing
Test the functions from exercises 02-04:
- `TestOrderTotal` — verify price calculation
- `TestOrderValidation` — test error cases
- `TestOrderJSON` — round-trip serialization

### 2. Table-driven tests
```go
func TestApplyDiscount(t *testing.T) {
    tests := []struct {
        name     string
        price    float64
        discount float64
        want     float64
    }{
        {"no discount", 100, 0, 100},
        {"10 percent", 100, 0.10, 90},
        {"full discount", 100, 1.0, 0},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // test logic here
        })
    }
}
```

### 3. Benchmarks
```go
func BenchmarkProcessOrders(b *testing.B) {
    orders := generateTestOrders(1000)
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        ProcessOrders(orders)
    }
}
```

### 4. Run and measure
```bash
go test ./... -v              # verbose
go test ./... -cover          # coverage
go test ./... -bench=.        # benchmarks
go test ./... -race           # race detector
```

## Key Concepts
- Test files end in `_test.go` (excluded from builds)
- Test functions start with `Test` and take `*testing.T`
- Table-driven tests are idiomatic — use them everywhere
- The race detector (`-race`) finds concurrency bugs

## Success Criteria
- [ ] Table-driven tests for core functionality
- [ ] `go test ./...` passes
- [ ] Coverage > 80%
- [ ] At least one benchmark written
- [ ] Race detector clean
