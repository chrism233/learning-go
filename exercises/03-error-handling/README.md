# Exercise 03: Error Handling

## Learning Objectives
- Understand Go's explicit error handling philosophy
- Create and wrap custom errors
- Use `errors.Is` and `errors.As` for inspection
- Build robust error chains

## Tasks

### 1. Basic error handling
Write a function that parses an order from a JSON string and handles:
- Invalid JSON → `fmt.Errorf("invalid JSON: %w", err)`
- Missing required fields → custom `ValidationError`
- Negative quantities → custom `BusinessRuleError`

### 2. Custom error types
```go
type ValidationError struct {
    Field   string
    Message string
}
func (e *ValidationError) Error() string { ... }
```

### 3. Error wrapping chain
- Parse → Validate → Process, wrapping errors at each layer
- Use `errors.Is(err, ErrNotFound)` to check specific errors
- Use `errors.As(err, &validErr)` to extract typed errors

### 4. Compare with Python
Write the same logic in Python with try/except, then in Go. Notice:
- Go: errors are values, checked at every call site
- Python: exceptions can fly up the stack unchecked

## Key Concepts
- `error` is just an interface: `Error() string`
- Always check returned errors — the `if err != nil` idiom
- `%w` verb in `fmt.Errorf` wraps errors (preserves chain)
- Never ignore errors (the compiler won't force you, but linters will)

## Success Criteria
- [ ] Custom error types defined
- [ ] Error wrapping with `%w`
- [ ] `errors.Is` and `errors.As` used correctly
- [ ] No unchecked errors in the codebase
