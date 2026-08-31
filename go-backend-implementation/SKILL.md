---
name: go-backend-implementation
description: Implement or change InvoicePilot Go backend behavior from mapped screens, flows, and endpoint contracts using golang-how-to and applicable specialized Go skills, then run separate Go review and independent endpoint and flow validation before frontend implementation begins.
metadata:
  source-invocation-policy: explicit-only
---

# Go backend implementation

Read
[the shared test-spec variables](../backend-implementation/references/test-spec-variables.md)
for the version-controlled and published design sources, repository paths,
persistence settings, report locations, and runtime variables. Implement the
requested backend change end to end using the repository's existing
architecture and conventions. Preserve unrelated code and make reasonable
assumptions unless missing information would materially change behavior or
risk.

The shared variables describe the active backend layout. Before a Go
implementation, verify that its source, test, fixture, and project-config paths
resolve to the intended Go module. Supply explicit runtime overrides when they
do not; do not silently write Go into Python-owned paths.

## Design and contract fidelity

Before changing production behavior, identify the target endpoint or flow
section and inspect all relevant material:

- the global model in `BACKEND_MANIFEST_PATH`, including entities, properties,
  relationships, and review findings;
- global assumptions, authorization profiles, endpoint defaults, consistency
  rules, scaling limits, and cross-index physical design;
- every table/index family referenced by the slice, including columns,
  relationships, mappings, indexes, routing, identifiers, rollover, retention,
  volume assumptions, and required behavior;
- every endpoint object in the slice, including direct reads and writes,
  queries and DSL, filtering, sorting, pagination, source filtering,
  request-bound work, background work, expected N and concurrency, performance,
  warnings, and unresolved facts;
- every associated screen target, visible example, and endpoint association;
- the relevant screen sketches in `FLOW_MAP_URL`, `FLOW_MAP_PATH`, and
  `SCREEN_SKETCHES_PATH`;
- every relevant flow group, screen placement, directed edge, and edge label in
  `FLOW_GRAPH_PATH`;
- the human-readable endpoint explanations and examples in
  `ENDPOINT_REFERENCE_URL` or `ENDPOINT_REFERENCE_PATH`;
- the critical-review and annotation-coverage findings;
- the relevant design rationale, audit findings, and open decisions;
- the existing implementation and tests for the same or nearest analogous
  behavior.

Use the sources according to what each one owns:

1. Explicit decisions in the current task override earlier project material.
2. The backend manifest owns the entity and property model, table/index
   contracts, global assumptions and authorization profiles, endpoint methods
   and paths, request and response contracts, reads and writes, queries,
   routing, consistency, business rules, async boundaries, scaling and
   performance assumptions, and screen-to-endpoint associations.
3. The flow graph owns directed screen transitions. Do not infer an edge merely
   because two screens appear related.
4. The manifest's screen targets and the sketches own intended visible states,
   fields, actions, and user-facing outcomes. Use them to ensure backend outputs
   can produce every mapped loading, empty, success, partial, expired, and
   failure state relevant to the target.
5. The rendered endpoint documentation and canvas are navigable views of the
   canonical sources. A disagreement with their underlying manifest, graph, or
   screen source is documentation drift to report and correct, not a second
   contract to choose silently.
6. Design rationale and audit files explain why the current shape exists. Open
   decisions are constraints or gaps, not permission to invent an answer.
7. Existing code is evidence of current behavior and compatibility obligations;
   it does not silently override the documented design.

Implement endpoints as contributors to the mapped user experience, not as
isolated HTTP operations. Trace each target endpoint to its screens, visible
fields and states, incoming and outgoing edges, persistence operations, worker
boundaries, and downstream endpoint inputs. Stay within the requested backend
scope; local-only presentation details do not require backend behavior.

The design material is strong evidence of intent, not infallible. Report every
contradiction or unresolved observable behavior. When the sources make an
error and its correction unambiguous, make the smallest evidence-backed fix and
update the canonical source and derived documentation together when they are in
scope. When multiple reasonable corrections would materially change visible
behavior, authorization, privacy, persistence, or synchronous/asynchronous
boundaries, stop and surface the decision instead of guessing. Record the
chosen interpretation in implementation evidence and tests.

## Go skill loading

For each task, load the primary skill and all applicable secondary skills at
the same time. Do not wait — load them together at the start. Read and apply
[`golang-how-to`](../cc-skills-golang/skills/golang-how-to/SKILL.md) to make that
selection; it owns the final routing decision. Do not load every downloaded Go
skill indiscriminately.

### Categories at a glance

Full catalog with "use when" hooks:
[`by-category.md`](../cc-skills-golang/skills/golang-how-to/references/by-category.md)

| Category | Skills |
| --- | --- |
| Code Quality | `golang-code-style` `golang-documentation` `golang-error-handling` `golang-lint` `golang-naming` `golang-safety` `golang-security` `golang-structs-interfaces` |
| Architecture & Design | `golang-concurrency` `golang-context` `golang-data-structures` `golang-database` `golang-dependency-injection` `golang-design-patterns` `golang-modernize` `golang-refactoring` |
| QA & Performance | `golang-benchmark` `golang-observability` `golang-performance` `golang-testing` `golang-troubleshooting` |
| Project Setup | `golang-cli` `golang-continuous-integration` `golang-dependency-management` `golang-gopls` `golang-pkg-go-dev` `golang-popular-libraries` `golang-project-layout` `golang-stay-updated` |
| APIs | `golang-graphql` `golang-grpc` `golang-swagger` |
| Dependency Injection | `golang-dependency-injection` `golang-google-wire` `golang-uber-dig` `golang-uber-fx` `golang-samber-do` |
| Frameworks | `golang-spf13-cobra` `golang-spf13-viper` |
| samber/\* | `golang-samber-do` `golang-samber-hot` `golang-samber-lo` `golang-samber-mo` `golang-samber-oops` `golang-samber-ro` `golang-samber-slog` |
| Testing | `golang-stretchr-testify` `golang-testing` |

## Subagent orchestration

For a multi-endpoint backend, build a directed dependency graph from the
canonical endpoint and flow contracts. Split it into independent,
flow-complete slices.

A slice must include every not-yet-implemented endpoint, worker, and shared
behavior needed to complete at least one mapped backend flow section. Previously
passing shared endpoints may be prerequisites. If a slice cannot complete a
flow, merge or expand it. If implementation reveals a missing dependency,
update the graph and remaining slices instead of resolving the shared contract
locally.

For multi-endpoint work, subagent orchestration is mandatory. The parent agent
must coordinate the dependency graph and acceptance gates; it must not
implement or review slices itself, and it must not replace required subagent
calls with a written plan. Wait for every required subagent result before
advancing its slice. If a required subagent type or delegation tool is
unavailable, report that as a blocker instead of silently performing the role
in the parent.

For each ready slice:

1. Spawn an implementation `worker` with the endpoint IDs, prerequisites,
   mapped flow sections, and explicit file ownership. It must apply the Go skill
   loading rule above, implement the complete slice, add focused implementation
   tests, and run targeted Go checks.
2. After implementation checks pass, spawn a separate review `worker` over the
   whole slice. It must read and apply
   [$go-backend-review](../go-backend-review/SKILL.md), make only
   behavior-preserving refinements, and return behavior defects to the
   implementation worker.
3. After review passes, invoke `endpoint_tester` separately for every endpoint
   in the slice. Every endpoint must pass or receive an explicitly accepted
   `PASS WITH DOCUMENTED GAPS`.
4. When every endpoint required by the slice's flow has accepted evidence,
   invoke `backend_flow_tester` for that `FLOW_SECTION`.
5. Return product defects to the slice implementation worker, preserving issue
   IDs and evidence. Review the affected code again, rerun affected endpoint
   tests under new run IDs, and rerun the backend flow test.

Independent slices may run concurrently only when their production file
ownership and test environments do not conflict. Require generated evidence
from every tester and never claim tests that did not run.

A passing backend-flow report and `backend-flow-handoff.json` are the gate for
frontend implementation of that section. Run `browser_flow_tester` only after
the corresponding frontend flow is implemented.

Backend implementation is complete when every endpoint belongs to a reviewed
slice, every endpoint has accepted endpoint-test evidence, every mapped backend
flow section has passing backend-flow evidence, and every reported defect or
blocker has a recorded disposition.
