---
description: Behavior-preserving deduplication review for Go HTTP services and Elasticsearch code, including extraction thresholds, query consolidation, and abstraction limits.
metadata:
  tags: [go, HTTP, Elasticsearch, DRY, deduplication, refactoring]
---

# Deduplication Review

Deduplicate only after current behavior and callers are understood. The goal is
one clearer implementation of the same contract, not fewer lines at the cost of
hidden variation.

## Decision rule

Duplication is acceptable when it keeps distinct behavior explicit, remains
local, and costs less to understand or change than the proposed abstraction.
Do not extract merely because two blocks look alike.

Repeated code becomes a strong consolidation candidate when it represents the
same stable concept and a correction or contract change would otherwise require
coordinated edits. Three similar occurrences are a useful signal, not a fixed
threshold. Extract earlier for an invariant that must remain identical; wait
longer when the variation is still evolving.

Before extracting:

1. Search for an existing function or package that already owns the concept.
2. Compare authorization, tenant scope, validation, persistence, consistency,
   error mapping, cancellation, and side effects.
3. Identify every meaningful difference.
4. Confirm the proposed abstraction makes those differences explicit.
5. Keep the code local when extraction would make the call path harder to trace.

## Prefer the smallest reuse mechanism

Use these in order unless the code gives a concrete reason otherwise:

1. Reuse an existing function directly.
2. Extract a small package-level function.
3. Parameterize only the stable variation.
4. Use middleware for genuinely shared transport behavior.
5. Use composition for stateful or external boundaries.
6. Introduce an interface at the consumer boundary when a real substitution is
   needed. Prefer concrete types when there is only one implementation.

Do not introduce generic base CRUD services, reflection-driven registries,
code generation, or configuration-driven dispatch merely to remove repeated
lines.

## HTTP boundaries

Consolidate repeated authentication, authority, request decoding, and dependency
acquisition only when public failure semantics remain identical. Do not merge:

- authentication and authorization;
- tenant authority and caller-supplied identifiers;
- public-token and owner-key authority;
- resources whose non-enumerability rules differ;
- endpoint-specific error mapping that only looks structurally similar.

Thin handlers may share transport helpers, but the shared helper must not
conceal which contract rule is being enforced.

## Elasticsearch queries and mutations

A shared query function may parameterize stable filters, sort, pagination,
source filtering, index selection, and routing. It must preserve:

- tenant scope and required routing;
- bounded result size and deterministic sorting;
- real-time versus near-real-time behavior;
- rollover-index selection;
- optimistic-concurrency requirements;
- documented response projection and error behavior.

Do not replace explicit bounded queries with a generic unbounded search helper.
Do not combine mutations whose idempotency, document IDs, refresh behavior, or
concurrency rules differ.

## External adapters and workers

Deduplicate provider interaction at the application adapter boundary, not by
wrapping arbitrary private calls. Preserve provider-specific outcome mapping,
retries, idempotency, checkpointing, leases, cancellation, and observability.

Share resource acquisition and cleanup only when they form a real lifecycle.
Do not create an abstraction for a one-off call.

## Review evidence

For each applied extraction, record:

- the repeated occurrences;
- why their behavior is equivalent;
- the chosen variation parameters;
- what public and persisted behavior was preserved;
- focused tests or checks that prove equivalence.

If equivalence cannot be proved, leave the occurrences explicit and report the
candidate instead.
