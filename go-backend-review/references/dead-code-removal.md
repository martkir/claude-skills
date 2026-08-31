---
description: >-
  Finding and safely removing dead Go code: search techniques, useful analysis
  tools, code that looks unreferenced but remains live, and deletion verification.
metadata:
  tags: [go, dead-code, deletion, refactoring, staticcheck, cleanup]
---

# Dead Code Removal

Deleting code is the highest-leverage edit available: it removes a maintenance
burden, a reading cost, and a place for bugs to hide, all at once. It is also
the edit most likely to break something invisibly because registrations,
interfaces, reflection, generated code, build constraints, and external callers
may not appear as direct calls.

The rule: **delete aggressively, but prove death first.**

## Finding Candidates

Cheap sweeps, roughly in order of signal:

```bash
# Compiler, vet, and configured static analysis.
go test ./...
go vet ./...
staticcheck ./...

# Coverage is a dead-code hint, never proof.
go test -coverprofile=coverage.out ./...
go tool cover -func=coverage.out

# Search bare and quoted forms, including configuration references.
rg -n --word-regexp 'processLegacyInvoice'
rg -n 'processLegacyInvoice'

# Inspect package dependencies and reverse dependencies in the module.
go list -deps ./...
go list -test -json ./...
```

Static analysis and coverage produce candidates, not proof. Exported symbols,
interface implementations, generated entrypoints, build-tagged files, and code
called by other repositories may remain live without a local direct call.

## Looks Dead, Is Live

Treat each pattern as live until its activation mechanism is checked:

| Pattern | Why a text search can miss it |
| --- | --- |
| HTTP, RPC, event, task, and signal handlers | Registered through routers, descriptors, generated code, or names |
| `init` functions and blank imports | Activated by package loading for side effects |
| Interface implementations | Called through an interface rather than the concrete type |
| Generated protobuf, GraphQL, DI, serialization, or mock code | Connected by generated registries and descriptors |
| Reflection and string-based registries | Names may live in configuration or struct tags |
| Files behind build tags or platform suffixes | Excluded from the current build but live elsewhere |
| cgo, plugins, linker directives, and exported symbols | Called outside ordinary Go references |
| Migration functions | Run by version or registration order; deleting may rewrite history |
| Persisted enum or discriminator values | Stored data still contains the value |
| Configuration fields and environment keys | Read by deployment systems or decoding rather than direct code |
| Code used only by tests, tools, examples, or benchmarks | Live in a different build or test entrypoint |
| Exported package API | May have callers outside the repository |

Verification means checking the registration, build, generation, interface, or
external-use mechanism—not merely searching for a direct call.

## Verifying a Deletion

1. Search bare identifiers, quoted strings, struct tags, configuration, and
   generated references.
2. Use `gopls` definitions, references, implementations, call hierarchy, and
   diagnostics when the workspace resolves.
3. Check every build context that matters: tags, platforms, cgo, tools,
   examples, tests, and generated packages.
4. Search beyond the repository for exported APIs or shared services. Deprecate
   rather than delete when external use cannot be excluded.
5. Before deleting, commit any uncommitted implementation changes owned by the
   assigned scope as a clean checkpoint. Do not pause for commit authorization,
   and never include unrelated worktree changes.
6. Delete the whole cluster: implementation, tests, fixtures, configuration,
   registrations, generated inputs, error values, imports, and dependencies.
7. Run `gofmt`, `go test ./...`, `go vet ./...`, configured lint/static analysis,
   and `go test -race ./...` when concurrency is affected.
8. Commit the proven dead-code removal separately, followed by other refinements
   in later commits.

## What Not to Delete

- Code merely suspected of being unused
- Anything whose only evidence of death is low test coverage
- Exported API without an authorized compatibility or deprecation plan
- Applied migrations or persisted values still present in real data
- Error handling for states believed to be impossible
- Build-tagged or generated code without checking its supported build context

## Reducing Without Deleting

- Replace a hand-rolled helper with a clear standard-library or existing
  repository equivalent.
- Collapse a pass-through layer that owns no policy, transaction, lifecycle, or
  external boundary.
- Keep interfaces at the consumer boundary; remove single-use producer-owned
  interfaces that add no substitution need.
- Let the datastore filter, sort, aggregate, and bound results instead of
  materializing an unbounded set in Go.
- Replace parallel implementations with a small parameter only when their
  behavior is proven equivalent.
- Remove defensive checks only when an equivalent invariant is already enforced
  and the observable error behavior remains identical.
