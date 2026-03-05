# Exercise 14: Building a CLI Tool

## Learning Objectives
- Build CLIs with `cobra` (same framework as kubectl, docker, helm)
- Flags, subcommands, configuration
- Build a useful Kafka admin tool
- Cross-compile and distribute

## Tasks

### 1. Scaffold with cobra
```bash
go install github.com/spf13/cobra-cli@latest
cobra-cli init kafka-tool
cobra-cli add topics
cobra-cli add consume
cobra-cli add produce
```

### 2. Implement subcommands
- `kafka-tool topics list` — list all topics
- `kafka-tool topics describe <topic>` — show partitions, configs
- `kafka-tool consume <topic>` — consume messages (like kafka-console-consumer)
- `kafka-tool produce <topic> --key=x --value=y` — send a message

### 3. Configuration
- Support `--broker` flag and `KAFKA_BOOTSTRAP_SERVERS` env var
- Config file with `viper` (YAML)
- Output formats: `--output=json|table|yaml`

### 4. Cross-compile
```bash
GOOS=linux GOARCH=amd64 go build -o kafka-tool-linux
GOOS=darwin GOARCH=arm64 go build -o kafka-tool-macos
GOOS=windows GOARCH=amd64 go build -o kafka-tool.exe
```

## Success Criteria
- [ ] CLI with subcommands and flags
- [ ] Config file + env var support
- [ ] Multiple output formats
- [ ] Cross-compiled for Linux/macOS/Windows
- [ ] Useful enough to replace some kafka-console-* commands
