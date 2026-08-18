# Repository instructions

## Purpose
Bumblebee is a read-only Go inventory collector for package, extension, developer-tool, and MCP metadata on macOS and Linux endpoints. It emits structured NDJSON and can match exact exposures from trusted catalogs.

## Layout
- `cmd/bumblebee/` contains the CLI, roots command, sinks, version reporting, and embedded self-test.
- `internal/` contains endpoint discovery, normalization, scanning, walking, output, OSV, and exposure logic.
- `docs/` defines inventory sources, transport, state, deployment, and versioned schemas.
- `threat_intel/` contains maintained exposure catalogs.
- `tools/osvcatalog/` generates catalogs from OSV data.

## Commands
Requires Go 1.25+.

- Build: `go build ./cmd/bumblebee`
- Test: `go test ./...`
- Test with race detection: `go test -race ./...`
- Vet: `go vet ./...`
- Check formatting: `gofmt -l .` (must print nothing)
- Self-test: `go build -o bumblebee ./cmd/bumblebee && ./bumblebee selftest`

## Contribution constraints
Keep changes small and focused, add or update tests for behavior changes, and update `README.md` for user-facing flags, profiles, ecosystems, or output fields. Prefer `t.TempDir()` and inline fixtures. Do not edit a published schema in place; create a new version directory and bump `model.SchemaVersion` together. Preserve catalog methodology, sources, and schema validity. Report vulnerabilities through GitHub private vulnerability reporting, not public issues.
