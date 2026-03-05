# Exercise 02: Types, Structs & Interfaces

## Learning Objectives
- Understand Go's type system and zero values
- Define structs with methods (value vs pointer receivers)
- Use interfaces for polymorphism (implicit implementation)
- JSON serialization with struct tags

## Tasks

### 1. Define an Order struct
```go
type Order struct {
    ID        string  `json:"orderId"`
    Customer  string  `json:"customerId"`
    Product   string  `json:"product"`
    Quantity  int     `json:"quantity"`
    Price     float64 `json:"price"`
}
```

### 2. Add methods
- `func (o Order) Total() float64` — value receiver
- `func (o *Order) ApplyDiscount(pct float64)` — pointer receiver (mutates)
- Understand when to use each

### 3. Define an interface
```go
type Processor interface {
    Process(order Order) error
}
```
- Implement it with `LogProcessor` and `EmailProcessor`
- Write a function that accepts `Processor` — polymorphism!

### 4. JSON round-trip
- Marshal an `Order` to JSON
- Unmarshal JSON back to an `Order`
- Compare with Python's `json.dumps`/`json.loads`

## Key Concepts
- Go has no classes — structs + methods + interfaces
- Interfaces are satisfied implicitly (no `implements` keyword)
- Zero values: `0` for numbers, `""` for strings, `nil` for pointers/slices/maps
- Pointer receivers can mutate; value receivers get a copy

## Success Criteria
- [ ] Order struct with JSON tags
- [ ] Methods with both receiver types
- [ ] Interface implemented by two types
- [ ] JSON serialization/deserialization working
