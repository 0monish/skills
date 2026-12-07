# Audit families and bounded fallback investigation

Use this reference during the full audit or when a targeted investigation reaches the relevant family. Record applicable coverage, exact evidence and exclusions. Do not treat an untested hypothesis as a confirmed violation.

| ID | Attack the assumption | Investigate / minimum acceptable evidence |
| --- | --- | --- |
| T01 | The diff is correct | Wrong refs, shallow history, ignored files, rename/delete/add, merge queue, dirty inputs; change set corresponds to tested revision. |
| T02 | Inventory is complete | Runner discovery mismatch, glob gaps, new tests, generated IDs, projects/setup, excluded tests; canonical inventory reconciles exactly. |
| T03 | Dependency edges are sound | Imports, aliases, re-exports, package boundaries, conditional exports, build transforms, runtime calls, reverse transitive closure and cycles. |
| T04 | Unknown means global | Attribute unknowns to exact syntax, resource or contract; test whether lexical binding, constant resolution, typed resource domains, or bounded registries remove ambiguity. |
| T05 | Non-code inputs cannot affect tests | Config, env keys, SQL/migrations, templates, JSON, localization, assets, fixtures, routes, schema/codegen and service contracts; map real consumers. |
| T06 | Shared helpers require everything | Global setup, barrels, shared mocks, service/bootstrap modules, common fixtures; distinguish real coupling from artificial graph fan-out. |
| T07 | Type-only changes are free | Preserve compiler/build/typecheck guarantees; verify emit, generated artifacts, decorators, transformations and runtime metadata before dropping runtime edges. |
| T08 | A green baseline can be reused | Exact provenance, inventory, inputs, trust level, retention, version and full-suite status; incompatible baseline cannot narrow execution. |
| T09 | Cached analysis is equivalent | Invalidate on graph/parser/resolver rules, content, configuration, lockfiles and relevant versions; check removed edges and stale inventory; cached and fresh results agree. |
| T10 | Browser tests are isolated | Source-to-spec mapping through routes/components/APIs/fixtures, browser projects, auth/storage setup, global config; preserve mandatory smoke and dependent setup. |
| T11 | Shards are balanced | Measure p50/tail duration, longest tests, skew, setup overhead, worker contention, service capacity; compare predicted versus actual load. |
| T12 | Cache hit means reuse | Effective scope/ref, exact versus partial match, actual bytes restored and reused, integrity, invalidation, eviction, warm/cold and post-merge cases. |
| T13 | Installation is test runtime | Separate OS packages, browser binaries, language dependencies, toolchain, network, build and service startup; pinpoint slow step and repeated bytes. |
| T14 | CI jobs cannot be removed | Duplicate discovery, graph construction, install, build, checks, matrix combinations, reruns, unnecessary serialization or triggers. |
| T15 | All green means all ran | Independent reconciliation of expected IDs vs execution receipts, completion status, duplicates, missing shards, failures, skips, wrong revisions, empty outputs. |
| T16 | Selective feedback equals release evidence | Required statuses, protected branches, deployment dependencies, full release policy and fallback; no unapproved reduction of release coverage. |
| T17 | Tests are independent | Order dependencies, leaked state, shared database/files/services, time/randomness, resource contention, hidden integration assumptions. |
| T18 | Faster is better | Compare critical path and runner cost, not just fewer files; quantify overhead, tail latency, correctness and maintenance cost. |
| T19 | The selector can verify itself | Selector and verifier trust boundary, workflow changes, receipt provenance, path normalization; use independent expected inventory and fail on inconsistent evidence. |
| T20 | Failure and drift are harmless | Missing artifacts, parser errors, changed runner image, unavailable cache/baseline, partial execution, timeouts, flaky failures; safe deterministic behavior. |

### Deep-dive: eliminate the fallback floor

Produce a reason histogram and rank uncertainty sources by the union of impacted test IDs and measured time, not raw occurrence count or summed overlapping fan-out. For each high-impact source, trace the shortest evidence path from uncertain operation to affected test IDs. Explain whether it is genuinely unbounded, bounded to a resource domain, or a scanner false positive.

Distinguish lexical shadowing from real global calls, compile-time references from runtime loading, literal/finite target sets from unrestricted dynamic resolution, and reads of data from execution of arbitrary code. Examples: a reader constrained to SQL migrations and journal data need not automatically imply arbitrary application-module loading; a bounded network client need not imply dynamic imports. Both can still affect their actual consumers and contracts. Verify constraints from code and regression tests; do not exempt a function based on its name, extension, comment or apparent intent.

Use a small explicit boundary only when its invariant is enforced in code and tested for drift. Resolve aliases, barrels, scope, finite registries and resource consumers rather than hiding uncertainty with ignores. Keep true shared dependencies shared. Propagate affected nodes through reverse reachability; scope unknowns only when the enclosing boundary is demonstrably closed. Otherwise expand to the safe domain or full suite. For each narrowed boundary, demonstrate that a change to the actual resource or contract still selects every relevant test.
