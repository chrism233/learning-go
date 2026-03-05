# Exercise 07: HTTP Server & REST API

## Learning Objectives
- Build an HTTP server with Go's standard library
- Implement RESTful CRUD endpoints
- Add middleware (logging, recovery)
- JSON encoding/decoding for request/response

## Tasks

### 1. Build an Order API
Endpoints:
- `POST /orders` — create order
- `GET /orders` — list all orders
- `GET /orders/{id}` — get by ID
- `PUT /orders/{id}` — update order
- `DELETE /orders/{id}` — delete order

### 2. Use only the standard library
Go 1.22+ has built-in routing:
```go
mux := http.NewServeMux()
mux.HandleFunc("GET /orders/{id}", getOrder)
mux.HandleFunc("POST /orders", createOrder)
```

### 3. Add middleware
- Logging middleware (method, path, duration)
- Recovery middleware (catch panics, return 500)
- CORS middleware

### 4. Integration test
Use `httptest.NewServer` to test without starting a real server.

## Key Concepts
- `http.Handler` interface: `ServeHTTP(w, r)`
- Middleware = function that wraps a handler
- `json.NewDecoder(r.Body).Decode(&order)` for request parsing
- `json.NewEncoder(w).Encode(order)` for response writing
- No framework needed for most Go APIs!

## Success Criteria
- [ ] Full CRUD API working
- [ ] Middleware chain (logging + recovery)
- [ ] Integration tests with httptest
- [ ] Proper HTTP status codes and error responses
