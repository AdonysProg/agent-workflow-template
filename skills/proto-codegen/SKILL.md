# Proto Codegen

## Purpose
Handle protobuf contract changes, code generation, and API compatibility safely.

## When to Use
- Adding, modifying, or removing proto fields or RPCs.
- Updating the proto submodule to pick up upstream changes.
- Fixing broken or stale generated code.
- Any change that touches `.proto` files or generated `.pb.go` / `_grpc.pb.go` files.

## Source of Truth

<!-- TEMPLATE: Replace with your project's proto source locations -->

| What | Location | Editable? |
|---|---|---|
| Proto source files | `<submodule-name>/` (git submodule) | Yes (edit here) |
| Generated Go stubs | `api/` | **NEVER** (regenerated) |
| Generated Python stubs | `<test-dir>/` | **NEVER** (regenerated) |
| Buf config | `buf.yaml`, `buf.gen.yaml` | Rarely |

## Standard Workflow

### Updating Proto Submodule Only
```bash
make sub-up          # Pull latest proto changes
make protoc          # Regenerate stubs
make test            # Verify nothing broke
```

### Modifying Proto Source
1. **Edit source** in the proto submodule directory (never in `api/`).
2. **Regenerate** with `make protoc`.
3. **Verify** the generated files in `api/` and test directories.
4. **Update service code** to use the new/changed types or RPCs.
5. **Update tests** to cover the new behavior.
6. **Run** `make test` to verify.

## Guardrails
- **NEVER** hand-edit `.pb.go` or `_grpc.pb.go` files.
- **ALWAYS** regenerate after any proto source change.
- **CHECK** downstream consumers before making breaking changes (removing fields, renaming RPCs).
- **PREFER** additive changes (new fields, new RPCs) over breaking changes.
- **VERIFY** both Go and Python stubs are regenerated when both exist.

## Troubleshooting

| Problem | Solution |
|---|---|
| Submodule directory is empty | `make sub-init` |
| Stale generated code | `make protoc` to regenerate |
| `buf` not found | Install buf: `go install github.com/bufbuild/buf/cmd/buf@latest` |
| Import path mismatch | Check `buf.gen.yaml` for correct `opt` paths |

## Quick Reference

| Action | Command |
|---|---|
| Initialize submodule | `make sub-init` |
| Update submodule | `make sub-up` |
| Regenerate all stubs | `make protoc` |
| Verify build | `make test` |
