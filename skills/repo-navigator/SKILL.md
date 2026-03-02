# Repo Navigator

## Purpose
Map incoming requests to the correct modules, files, tests, and commands in this repository.

## When to Use
- Starting any change to identify which files and modules are affected.
- Resolving ambiguity about where code should live.
- Finding the right test directory for a given source file.
- Choosing the correct build or test command.

## Routing Rules

<!-- TEMPLATE: Replace these with your project's actual routing rules -->

| Request Type | Target Directory | Test Location | Command |
|---|---|---|---|
| Service handler changes | `internal/server/` or `server/` | `test/` | `make test` |
| Data model changes | `internal/model/` or `models/` | `test/` | `make test` |
| API client changes | `internal/client/` or `client/` | `test/` | `make test` |
| Configuration changes | `cmd/` | Manual verification | `make bins` |
| Proto changes | Proto submodule (never `api/`) | Regenerate stubs | `make protoc` |
| Dependency changes | `go.mod` | `make test` | `go mod tidy` |
| Build/CI changes | `pipeline/`, `Dockerfile`, `Jenkinsfile` | Manual verification | `make docker-images` |
| Test changes | `test/` | Self-verifying | `make test` |

## Module Structure

<!-- TEMPLATE: Replace with your project's directory breakdown -->

```
project-root/
+-- cmd/              # Application entry point
+-- internal/         # Core business logic
|   +-- server/       # Service handlers
|   +-- client/       # External API clients
|   +-- model/        # Data models
+-- api/              # Generated code (DO NOT EDIT)
+-- test/             # Unit tests
+-- pipeline/         # CI/CD scripts
+-- Makefile          # Build automation
+-- Dockerfile        # Container build
```

## Key Reminders
- **Generated code**: never edit files in `api/`. They are regenerated from proto sources.
- **Proto workflow**: edit the proto source, run `make protoc`, then update service code.
- **Test pattern**: tests use testify/suite. New test packages need a `*suite_test.go` file.
- **Build**: use `make test` before finishing any change.

## Quick Command Reference

<!-- TEMPLATE: Replace with your project's actual commands -->

| Action | Command |
|---|---|
| Run unit tests | `make test` |
| Build binaries | `make bins` |
| Regenerate proto stubs | `make protoc` |
| Initialize submodules | `make sub-init` |
| Update submodules | `make sub-up` |
| Run functional tests | `make functional-test` |
| Tidy Go modules | `go mod tidy` |
