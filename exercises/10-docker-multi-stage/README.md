# Exercise 10: Docker Multi-Stage Builds

## Learning Objectives
- Build minimal Go Docker images with multi-stage builds
- Compare image sizes across languages
- Set up Docker Compose for local development

## Tasks

### 1. Multi-stage Dockerfile
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o server .

FROM scratch
COPY --from=builder /app/server /server
ENTRYPOINT ["/server"]
```

### 2. Compare image sizes
Build the same app in Python, Go, and Rust and compare:
```bash
docker images | grep order
```

### 3. Docker Compose
Create a `docker-compose.yaml` with:
- Your Go API server
- PostgreSQL
- Kafka (using Redpanda for simplicity)
- Redis

### 4. Kubernetes deployment
Deploy the Go API to Kubernetes with appropriate resource limits (hint: Go needs far less memory than Python).

## Success Criteria
- [ ] Go image < 15MB from `scratch`
- [ ] Docker Compose stack running locally
- [ ] Image size comparison documented
- [ ] Kubernetes deployment with right-sized resource limits
