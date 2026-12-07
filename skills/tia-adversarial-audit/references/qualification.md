# Qualification controls

For an implementation, add regression checks for each root cause using the repository's existing test conventions. Compare old and new selection on the same change set. Validate the full suite and required lint, typecheck, build and workflow checks as dictated by repository rules. Record exact revisions, commands and results; a dry run or plan is not execution.

Minimum applicable adversarial cases (mark non-applicable with a reason):

- Leaf and high-fan-out edits; new, removed and renamed files/tests; changed test helpers; alias/re-export cycles; workspace boundaries.
- Global setup, configuration, lockfile, compiler/build and environment-contract changes; resource-only and generated-input changes; actual bounded and unbounded runtime edges; shadowed identifiers.
- Invalid baseline, wrong revision, changed selector/schema, missing history, parser failure and stale analysis cache. Confirm safe broadened coverage, not accidental zero-test success.
- Browser/source changes, backend contract changes and mandatory smoke/setup behavior; sharding with skew and worker contention where relevant.
- Missing/duplicate/wrong-revision receipts, failing test, unexplained skip, canceled or empty shard, corrupted cache and changed dependency fingerprint. Confirm the verifier refuses to certify incomplete evidence.

Use benign local fixtures and known regression cases, or small reversible test-only changes in an authorized isolated environment, to challenge whether relevant tests are selected and an expected regression is detected. Do not modify production state or push experiments without permission.

Run full-versus-selected differential checks for representative revisions; compare results, not just counts. Where feasible, run shadow selection against full CI before enabling enforcement. Any reproducible missed regression blocks rollout; zero misses in sampled cases is evidence, not a proof for all future changes.

Where authorized, qualify on the real hosted CI across PR, merge/base, cold/warm and required release paths. Do not confuse local success, same-PR cache reuse, or a green required job with complete hosted rollout. If qualification is unavailable, state exactly what remains unverified.
