# Exercise 01: Hello Go + Project Structure

## Learning Objectives
- Create and build Go modules with `go mod`
- Understand packages, imports, and visibility rules
- Use core standard library packages (`fmt`, `os`, `strings`)
- Master the edit-compile-run cycle

## Tasks

### 1. Create a new module
```bash
mkdir hello-go && cd hello-go
go mod init github.com/yourname/hello-go
```

### 2. Write a CLI greeting tool
Build a program that:
- Accepts a name via command-line argument (`os.Args`)
- Prints a formatted greeting
- Handles missing arguments gracefully
- Uses `strings.ToUpper()` for emphasis

### 3. Add a separate package
- Create `greet/greet.go` with an exported function `Hello(name string) string`
- Import it from `main.go`
- Understand: uppercase = exported, lowercase = private

### 4. Format and vet
```bash
go fmt ./...
go vet ./...
go build -o hello .
./hello World
```

## Key Concepts
- `go mod init` creates a module (like `npm init` or `pip` + `setup.py`)
- Every `.go` file starts with `package xxx`
- `main` package + `func main()` = executable
- No semicolons, no parentheses around `if` conditions
- `:=` for short variable declaration (type inferred)

## Success Criteria
- [ ] Module builds without errors
- [ ] Uses a separate package with exported function
- [ ] `go vet` reports no issues
- [ ] Understands the difference between `go run` and `go build`
