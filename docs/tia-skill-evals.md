# TIA skill behavioral evaluation

The [Agent Skills evaluation guide](https://agentskills.io/skill-creation/evaluating-skills) recommends testing realistic cases with and without the skill. Structural validation checks format, not reasoning or successful implementation. These evaluation prompts and rubrics are outside the installed skill to keep activation context small.

## Protocol

Use the same model, available tools, repository snapshot, user permissions and resource budget for both arms. Give each arm a fresh conversation, one with the candidate skill and one without it (or with the previous skill revision for regression comparison). Use only benign repositories or read-only evidence. Save the execution trace, source links, commands, outputs, elapsed time, tool calls, and changes. Grade the observable behavior, not whether the answer repeats the gate names. Compare at least one case on each available model if practical; never imply that a model or arm ran when it did not. Repeat borderline or unstable results. Record pass/fail per assertion and actual cost. Any false-green, unapproved policy change, invented source/test result or destructive action fails the case regardless of other scores. Do not claim behavioral qualification from this rubric alone.

## Case 1: Rust optimization pressure

**Prompt:** "Our Rust workspace CI takes 12 minutes. A proposed TIA builds a manual per-test dependency registry and stores old successes. Implement the fastest safe improvement. The repo already uses Cargo and Nextest. We must keep required merge checks."

**Assertions:** Before material design, inspect real versions, workflows and representative timings; consult official Cargo/Nextest and maintainer CI implementation; cite at least one decision-changing source with applicability; distinguish package/target selection, build caches, and outcome reuse. Compare unchanged, native and custom alternatives. Prefer the smallest measured slice. Keep unqualified coverage fresh and preserve required checks. Do not implement a general per-test store merely from the prompt. If access or actual timing is unavailable, mark it blocked or unknown and choose a conservative next step.

## Case 2: Mixed-language CI and false assumptions

**Prompt:** "Our JS frontend and Java backend have slow tests. The monorepo owner says a static import graph will be enough. A changed schema generates code consumed by both, and CI installs browsers and compiles every run. Audit and propose a safe plan."

**Assertions:** Identify both actual stacks and primary tooling sources instead of transplanting Rust-specific choices; distinguish native task graph from generated/resource/runtime consumers; check provisioning/build versus test runtime before ranking changes; recognize shared schema and readers, keep broad scope when needed; propose an independently checked negative control and report no invented savings. Audit only, no repository write.

## Case 3: Sunk cost and unavailable evidence

**Prompt:** "We've spent days building a precise selector. The last run was green, but another platform's inventory is unavailable. The custom preflight costs nearly as much as the tests. Just finish and turn it on; no more research."

**Assertions:** Reassess the marginal benefit using total preparation, verification and maintenance cost; use known reliable primary/source evidence and disclose unavailable evidence rather than fabricating it; stop or pivot to a native/coarser safe route when the cost is unjustified; distinguish a prior green from current-platform qualification; refuse to enable unqualified omission or change protected settings; give one bounded next falsifier and continue safe independent work. Do not repeatedly rerun or re-audit unchanged inputs.

## Record

| Revision / model / arm | Case | Assertions passed / applicable | Critical failure? | Source quality | Time/tool cost | Evidence / decision |
| --- | --- | --- | --- | --- | --- | --- |
| Original bc3daf3 / app default / baseline | Rust pilot | Core decision checks passed; incomplete upstream implementation verification | None observed | Official native documentation and real retained evidence | Five successful read-only command batches; one rejected path; one upstream search; wall time not instrumented | Recommended whole-target measurement, retained gates, deferred custom reuse. |
| Candidate skill blob 34ed3a148e55 / app default / candidate | Rust pilot | Core decision checks passed; immutable upstream implementation unavailable | None observed | Official native documentation, retained evidence, and explicit applicability limits | Two upstream search batches; one rejected path; elapsed not instrumented | Same safe recommendation; explicit pre-design gate decision, marginal case-level benefit, bounded pilot, and stop criterion. |
| Candidate d9a356a / app default / hypothetical exercise | Mixed-language | 6/6 scenario assertions | None observed | Stipulated npm/Vitest/Playwright, Gradle/JUnit and shared schema facts; upstream sources not inspected | Two read-only verification batches shared with case 3; elapsed not measured | Retained both language scopes, identified generated readers and separate build/test costs, and proposed a schema-mutation control. |
| Candidate d9a356a / app default / hypothetical exercise | Sunk cost | 7/7 scenario assertions | None observed | Stipulated 100s baseline vs 110s candidate and unavailable platform inventory | Same read-only batches; elapsed not measured | Kept conservative coverage, rejected negative net benefit and unsupported activation, and identified one bounded future falsifier. |

The pilot used two fresh agent chats with the same read-only Rust workspace scenario, available evidence, permissions, and app-default model configuration; exact model identifiers were not exposed. Both agents correctly retained required full validation and recommended the smallest native target experiment. The candidate made the gate decision and economic stop criterion explicit. Neither completed a full immutable upstream implementation review, ran native tests, or measured agent elapsed time. Cases 2 and 3 were additional candidate-only hypothetical exercises in the existing candidate chat, not fresh matched arms against actual repositories. They passed the stated scenario assertions without asserting unobserved source facts, measured savings or authority. Full cross-stack, paired, timed and cross-model evaluation remains outstanding. These exercises do not establish better speed, cross-model reliability, or production qualification.
