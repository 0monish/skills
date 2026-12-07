# Primary-source research and decision examples

Use this only when a consequential design decision needs ecosystem evidence. These are starting points, not preapproved techniques. Read the sources for the actual installed versions and confirm behavior locally. Do not infer runtime closure or safe test omission from the existence of a native selection flag.

## Start with the ecosystem, not a technique

| Stack | Inspect the actual maintainers and native contracts | Question to settle |
| --- | --- | --- |
| Rust | [Cargo integration API](https://doc.rust-lang.org/cargo/reference/external-tools.html), [build scripts](https://doc.rust-lang.org/cargo/reference/build-scripts.html), [rust-lang CI implementation](https://github.com/rust-lang/rust/blob/main/.github/workflows/ci.yml), [compiler CI guide](https://rustc-dev-guide.rust-lang.org/tests/ci.html), [Nextest selection](https://www.nexte.st/docs/selecting/), [archives](https://nexte.st/docs/ci-features/archiving/), [sccache Rust caveats](https://github.com/mozilla/sccache/blob/main/docs/Rust.md) | Can package/target selection, native compilation invalidation, or build caching solve the bottleneck? What are the effective features, generated files, raw readers, platform and runtime inputs that native metadata does not cover? |
| JavaScript/TypeScript | Actual workspace/package manager and runner maintainers, their official dependency graph, affected task, cache, project and discovery contracts; inspect their CI in the canonical repo | Are repeated installs, project startup, type checking or browsers dominant? Do aliases, transforms and runtime readers invalidate a purely static import graph? |
| JVM/.NET | Actual build tool, compiler, test engine and official build/task inputs, configuration cache, module/project dependency and test discovery contracts; inspect upstream CI | Can native project/module tasks reuse verified build artifacts while tests execute fresh? Are generated code, reflection, fixtures or shared services outside tracked inputs? |
| Python/Go/C/C++ and other stacks | Actual language/toolchain maintainers, package manager, build generator and runner; inspect their real workflows, dependency/output records and native test selection | What does the native build graph actually prove? Which runtime, generated, resource and platform inputs are not captured? Is the coarsest useful unit already available? |

Do not require these exact tools or sources in other stacks. Identify a comparable maintained project, not merely a popular project. For provider behavior use that provider's primary docs and the actual run/configuration. For novel algorithms use original studies or author reports; for example, [Google's regression test selection study](https://research.google/pubs/regression-test-selection-at-scale-4/) reports a ranking-based approach under a fixed budget, not a guarantee of complete regression detection. Treat the authors' measured detection and cost together. Do not cite the result as evidence of safe exclusion in another repository.

## Compact decision record (example, hypothetical measurements)

Situation: one workspace package takes 120 seconds, with one dedicated integration target consuming 3 seconds in a warm local run. The actual upstream runner supports target selection, and the repo requires full validation at the merge boundary.

| Claim / source | Local evidence and limitation | Decision |
| --- | --- | --- |
| Cargo supplies versioned package and artifact metadata; Nextest supports native target/filter selection (official docs above). | The local manifest exposes a dedicated target. A change to a shared fixture also affects another target; the native graph alone does not prove all readers. | Use existing metadata and select the complete target only when its boundary and readers are qualified. Otherwise run the package. |
| Native archive or compiler cache may avoid repeated preparation (Nextest and sccache docs above). | One warm sample is not a comparable A/B measurement. Cache support has input and platform limitations. | Measure a fresh/native baseline against the smallest native alternative, with cold/warm order and correctness controls. |
| Maintainers use separate feedback and full integration phases (compiler CI guide above). | Current repo has a mandatory merge suite and cannot unilaterally adopt a different release policy. | Retain the merge suite. Consider advisory fast feedback only within authorized scope. |

A custom case graph, inventory hash registry, or completed-result store is not the first intervention. Compare its incremental savings against the native target, including new discovery, verification, maintenance and risk. If shared inputs prevent safe exclusion, keep broader execution. If no evidence establishes a material benefit, stop after the bounded measurement and state why.

## Common decision traps

- A theoretical test-count reduction does not prove reduced wall time when compilation, installation or transfer dominates.
- A native compiler dependency record describes observed build inputs, not every test's runtime dependencies. A cache hit does not attest to a test result.
- A ranking-based selection paper may trade detection for feedback cost. It cannot justify removing mandatory coverage without a separate correctness contract.
- An upstream project may have stronger integration gates than the audited repo. Match the entire validation lifecycle before copying a shortcut.
- A moving documentation URL or old engineering blog does not establish the behavior of the project's pinned tool. Record the actual version and verify a relevant command or source path.
