# Exercise 04: Slices, Maps & Standard Library

## Learning Objectives
- Master slices (dynamic arrays) and maps (hash maps)
- Use Go's powerful standard library
- Write idiomatic Go with range loops and multiple returns

## Tasks

### 1. Order processing pipeline
Build a pipeline that:
- Reads orders from a JSON file (`os.ReadFile` + `json.Unmarshal`)
- Filters by minimum price (`>= $50`)
- Groups by product (`map[string][]Order`)
- Sorts each group by price (`sort.Slice`)
- Writes summary to stdout

### 2. String processing
- Parse CSV lines with `strings.Split`
- Convert types with `strconv.Atoi`, `strconv.ParseFloat`
- Build formatted output with `strings.Builder`

### 3. File I/O
- Read with `os.Open` + `bufio.Scanner` (line by line)
- Write with `os.Create` + `fmt.Fprintf`
- Always `defer file.Close()`

## Key Concepts
- Slices are references to underlying arrays — be careful with `append`
- Maps are unordered — don't rely on iteration order
- `range` returns `(index, value)` for slices, `(key, value)` for maps
- Use `_` to discard unwanted return values

## Success Criteria
- [ ] Read/write JSON files
- [ ] Filter, group, and sort collections
- [ ] Use `defer` for cleanup
- [ ] Comfortable with standard library packages
