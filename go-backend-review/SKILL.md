---
name: go-backend-review
description: Review a completed Go backend in a separate behavior-preserving pass, proving and removing dead code, collapsing unnecessary indirection, reducing duplication, and applying readable Go idioms before independent endpoint and flow testing.
metadata:
  source-invocation-policy: explicit-only
  origin: adapted-from-backend-review
  sources:
    - name: backend-review
      path: ../backend-review/SKILL.md
    - name: golang-how-to
      url: https://github.com/samber/cc-skills-golang/blob/main/skills/golang-how-to/SKILL.md
---

# Go Backend Review

Run this as a separate pass after backend behavior is implemented and before
independent endpoint or backend-flow acceptance testing. Read and apply
[`golang-how-to`](../cc-skills-golang/skills/golang-how-to/SKILL.md) for the Go
principles the implementation should satisfy, then review the completed change
and its surrounding authorized scope.

Implementation should already have removed its temporary scaffolding, newly
introduced redundancy, and directly superseded in-scope paths. Verify that
local hygiene, then perform the systematic dead-code and refinement review that
would be inappropriate to mix into feature implementation.

This review may refactor production Go and remove proven dead code. It must not
add features, change externally observable behavior, silently fix a product
contract, or broaden the assigned review scope. Return behavior defects to the
implementation agent.

## Go skill loading

For each task, load the primary skill and all applicable secondary skills at
the same time. Do not wait — load them together at the start. Use
`golang-how-to` to make the final selection; do not load every skill below when
the reviewed code does not contain that concern.

| Review concern | Primary | Also load when applicable |
| --- | --- | --- |
| Navigate code, find references, inspect diagnostics, or apply safe semantic edits | `golang-gopls` | — |
| Remove dead code, collapse indirection, deduplicate, or restructure packages | `golang-refactoring` | `golang-naming`, `golang-code-style`, `golang-project-layout` |
| Review formatting, readability, naming, or static-analysis findings | `golang-code-style` | `golang-naming`, `golang-lint` |
| Replace deprecated or old-style Go while preserving behavior | `golang-modernize` | `golang-lint` |
| Review errors, wrapping, API error translation, or recovery | `golang-error-handling` | `golang-safety` |
| Review nil handling, numeric conversions, resource lifetimes, aliasing, or panic risks | `golang-safety` | `golang-data-structures` when collection or copy semantics matter |
| Audit trust boundaries, injection, secrets, filesystem, network, or vulnerability exposure | `golang-security` | `golang-safety`, `golang-lint` |
| Review structs, interfaces, embedding, receiver choices, or abstractions | `golang-structs-interfaces` | `golang-design-patterns`, `golang-naming` |
| Review goroutines, channels, locks, worker pools, cancellation, or deadlines | `golang-concurrency` | `golang-context` |
| Review queries, transactions, connection pools, migrations, or persistence | `golang-database` | `golang-error-handling`, `golang-security`, `golang-context` |
| Review tests, fixtures, fuzzing, mocks, or coverage | `golang-testing` | `golang-stretchr-testify` when Testify is used |
| Investigate a demonstrated latency, allocation, CPU, or memory concern | `golang-benchmark` | `golang-performance` after measurement, `golang-troubleshooting` for root cause |
| Review logging, metrics, tracing, profiling, or production signals | `golang-observability` | `golang-samber-slog` when a samber slog package is used |
| Review module changes, resolved dependencies, package APIs, versions, or vulnerabilities | `golang-dependency-management` | `golang-pkg-go-dev`; `golang-popular-libraries` only when library selection is in scope |
| Review a gRPC, GraphQL, or OpenAPI boundary | `golang-grpc`, `golang-graphql`, or `golang-swagger` | `golang-testing`, `golang-error-handling` |
| Review dependency injection | `golang-dependency-injection` | Only the implementation in use: `golang-google-wire`, `golang-uber-dig`, `golang-uber-fx`, or `golang-samber-do` |
| Review CLI commands or layered configuration | `golang-cli` | `golang-spf13-cobra`, `golang-spf13-viper` as used |
| Review code importing samber helpers | Matching skill: `golang-samber-lo`, `golang-samber-mo`, `golang-samber-oops`, `golang-samber-ro`, `golang-samber-hot`, or `golang-samber-slog` | The secondary skills selected by `golang-how-to` |
| Review Go documentation changed in the authorized scope | `golang-documentation` | `golang-naming` |

## Review principle

Complexity is the enemy, and subtraction is the highest-leverage review action.
Question every source of size, coupling, indirection, nesting, state, branching,
data-model complexity, dependency, distributed coordination, configuration,
duplication, and special-case behavior. Keep complexity only when its payoff can
be stated in one sentence.

Refining never changes *what* the code does, only *how*. If a proposed refactor
would alter behavior, stop and report it as implementation work. Removing
provably dead code preserves behavior because nothing can reach it.

## Subtract before you simplify

Read the implementation and establish its current behavior before proposing
changes. Search for existing helpers, service methods, types, and analogous
features. Identify what the completed implementation superseded and which old
paths no longer have callers.

Within the authorized review scope, remove every item you can prove is dead:

- unreachable branches and conditions that can no longer be false;
- functions, types, structs, interfaces, fixtures, and tests with no remaining
  use;
- imports, constants, variables, configuration, and dependencies nothing reads;
- commented-out code;
- compatibility shims for unsupported Go versions;
- superseded endpoints, workers, feature flags, and code paths.

Delete the whole dead cluster rather than leaving its types, fixtures,
configuration, tests, imports, or error values behind. Prefer a smaller diff
when two changes are equally clear, but never substitute cleverness for
readability.

## Prove death first

Go can hide live callers behind interface dispatch, registration, `init`
functions, blank imports, build tags, generated code, reflection, strings, and
framework conventions. A search miss, missing documentation, or low coverage
is not proof.

Before deleting a candidate, check as applicable:

- bare and quoted references;
- route, task, event, signal, fixture, CLI, RPC, and plugin registrations;
- blank imports, `init` functions, generated registries, and package side
  effects;
- reflection, build tags, `go:generate`, cgo, linker symbols, and configuration
  strings;
- migrations and persisted enum or discriminator values;
- public or cross-repository callers;
- interface implementations, test-only use, build entrypoints, and deployment
  entrypoints.

Treat the candidate as live until the relevant registration or external-use
mechanism has been checked. If death cannot be proved, report the candidate and
leave it in place. Read
[Dead-code removal](references/dead-code-removal.md) for the complete
verification procedure.

## Reduce without changing behavior

After deletion, review the remaining code for unnecessary complexity:

- collapse pass-through handler, controller, manager, service, repository, DAO,
  or adapter layers that own no decision or boundary;
- keep the handler-to-datastore path to one or two meaningful hops unless
  another layer owns a concrete transaction, policy, reusable query boundary,
  or external adapter;
- flatten packages and remove one-file directories when the authorized review
  scope permits it;
- remove stable duplication, waiting for three or more similar occurrences
  before extracting a new abstraction;
- prefer sibling helper calls over deep helper chains;
- prefer package-level functions to stateless types and direct calls to dynamic
  registries;
- replace hand-written behavior with clear standard-library, HTTP framework,
  validation, database, Elasticsearch, or adapter behavior already used by the
  repository;
- remove speculative state, pointer fields, configuration flags, dependencies,
  caches, queues, and special cases only when doing so preserves the established
  contract and data compatibility.

Use [Deduplication patterns](references/deduplication-patterns.md) when that
review mode applies.

## Review workflow

1. Read the contract, completed implementation, nearest analogue, and relevant
   tests.
2. Trace the deepest request path and package path; inventory unnecessary size,
   coupling, indirection, nesting, state, branching, data-model complexity,
   dependencies, distributed boundaries, configuration, duplication, and
   special cases.
3. Find deletion candidates and prove or reject each one using the relevant
   registration and external-use checks.
4. Before deleting, follow the commit discipline below and create the scoped
   implementation checkpoint when needed.
5. Delete proven dead clusters first and commit them as a deletion-only change.
6. Simplify duplication and indirection with the smallest behavior-preserving
   edits. Do not mix in feature work or bug fixes.
7. Run `gofmt`, focused regression tests, `go vet`, configured lint, and
   applicable static or vulnerability checks. Run broader and race-enabled
   tests when the affected surface requires them.
8. Report removed code, retained candidates and why they could not be proven
   dead, other refinements, commands and results, and any behavior issue returned
   to implementation.

Do not create endpoint or flow acceptance matrices in this review. The
independent `endpoint_tester` and `backend_flow_tester` own those tests after
reviewed production code is ready.

## Commit discipline

This skill authorizes the review worker to create the commits needed for this
review. Do not pause to request commit authorization.

Before deleting code, commit any uncommitted implementation changes in the
assigned scope as a clean checkpoint. Then commit proven dead-code removal in a
separate deletion-only commit. Put other behavior-preserving refinements in
later commits so the deletion remains independently reviewable and reversible.

Stage and commit only files or changes owned by the assigned review scope. Never
include unrelated worktree changes. If a clean scoped commit cannot be created
without including unrelated changes, leave repository history untouched,
continue the review in the working tree, and report why commits were skipped.

## What not to remove

- Do not refactor everything at once; remove proven dead code first, then reduce
  duplication, then apply idioms.
- Do not change behavior while simplifying; change only *how*, never *what*.
- code merely suspected of being unused;
- behavior whose only evidence is missing test coverage;
- public API without an authorized deprecation path;
- migrations that have run in a real environment;
- error handling solely because the state seems impossible;
- data fields, configuration, or adapters whose compatibility obligations have
  not been established.

## Completion criteria

The review is complete when behavior remains unchanged; every deletion has
positive evidence; dead clusters and directly superseded paths in the authorized
scope are removed; unnecessary duplication and pass-through indirection are
reduced; relevant checks pass; deletion and other refactors are reviewable
separately; and unresolved candidates or product issues are explicitly handed
back rather than guessed.
