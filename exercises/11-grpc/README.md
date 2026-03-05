# Exercise 11: gRPC Services

## Learning Objectives
- Define services with Protocol Buffers
- Generate Go code with `protoc`
- Implement unary and streaming RPCs
- Understand gRPC vs REST trade-offs

## Tasks

### 1. Define a proto file
```protobuf
service OrderService {
  rpc CreateOrder(CreateOrderRequest) returns (Order);
  rpc ListOrders(ListOrdersRequest) returns (stream Order);
}
```

### 2. Generate and implement
```bash
protoc --go_out=. --go-grpc_out=. order.proto
```

### 3. Implement server + client
- Unary: CreateOrder, GetOrder
- Server streaming: ListOrders (stream results)
- Add deadlines and metadata

### 4. gRPC Gateway (bonus)
Add a REST gateway so the same service serves both gRPC and HTTP/JSON.

## Success Criteria
- [ ] Proto file defined and code generated
- [ ] Server with unary + streaming endpoints
- [ ] Client that calls the server
- [ ] Understand when gRPC beats REST
