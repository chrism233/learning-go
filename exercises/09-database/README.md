# Exercise 09: Database Access

## Learning Objectives
- Use `database/sql` with PostgreSQL (`pgx` driver)
- Manage connection pools and contexts
- Write transactions and prepared statements
- Handle NULL values with `sql.NullString`

## Tasks

### 1. Set up PostgreSQL
```bash
docker run -d --name postgres -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16
```

### 2. CRUD operations
- Create an `orders` table
- Insert, select, update, delete with parameterized queries
- Always use `context.Context` for timeout control

### 3. Transactions
```go
tx, err := db.BeginTx(ctx, nil)
// ... operations ...
tx.Commit() // or tx.Rollback()
```

### 4. Connection pooling
Configure `db.SetMaxOpenConns()`, `db.SetMaxIdleConns()`, `db.SetConnMaxLifetime()`.

## Success Criteria
- [ ] CRUD operations working
- [ ] Transactions with rollback on error
- [ ] Connection pool configured
- [ ] Context-aware queries with timeouts
