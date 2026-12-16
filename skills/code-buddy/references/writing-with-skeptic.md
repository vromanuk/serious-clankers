# Writing with skeptic

Skeptic is the only source of engineering rules. This file copies none of them. It maps which skeptic stages to
load **before presenting** any target API, decision option, or code step, how to apply them while comparing
options and writing code, and how to run them on each piece before showing it in the HTML workbench.

Paths are relative to the skills folder (`~/.agents/skills`).

## Before presenting a piece: load its stages from disk

Read each mapped stage's `SKILL.md` **and** the `references/*.md` files it names (including their examples) directly
from disk before every API, decision, or build step — never rely on memory or compacted conversation summaries. After
any context compaction or at the start of a new step, re-read the mapped files from disk and record the exact
reference filenames loaded inside the HTML workbench (Decision card audit footer or Build Tracker step card).

| Presenting | Load |
|---|---|
| Every piece | `skeptic-naming`, `skeptic-comments`, `skeptic-hard-rules` |
| Event scenarios: edge cases and failure handling | `skeptic-purpose` (real need), `skeptic-reliability` (calls to outside systems, retries, restarts), `skeptic-testability` (`pure-core.md`: decisions as data) |
| Public API: job struct, methods, public data types | `skeptic-architecture` (`components.md`, `component-api.md`, `type-driven.md`, `rust-apis.md`), `design-components` (`guide.md`, `philosophy-of-design.md`), `skeptic-complexity`, `skeptic-solid` |
| Decision code (no IO) | `skeptic-testability` (`pure-core.md`, `testing.md`), `skeptic-architecture` (`type-driven.md`: enum of states or typestate), `skeptic-complexity`, `skeptic-conventions` |
| IO parts: clients, wrappers, callbacks | `skeptic-architecture`, `skeptic-reliability` (remote calls, queues, retries, shutdown), `skeptic-security` (TLS, keys, untrusted input) |
| Async code: tasks, locks, channels, `select!`, cancellation | `skeptic-async` and the references it names |
| Settings, defaults, constants | `skeptic-comments` (`comments.md` § Settings and numbers), `skeptic-naming` (public API), `skeptic-reliability` (limits, timeouts) |
| Errors | `skeptic-complexity` (error design), `skeptic-architecture` (`rust-apis.md`) |
| Metrics, logs, spans | `skeptic-observability` (and the `observability` skill it loads) |
| Tests | `skeptic-unit-tests` (and the `unit-tests` skill), `skeptic-testability` (`testing.md`); one test for each agreed Given/When/Then scenario in Section 3; when the crate has a `spec/SPEC.md`, the project's `spec-driven-development` skill, and one test for each acceptance criterion the change adds or changes |

Before the first piece of a session, read the Scars list in `skeptic/SKILL.md`: the misses skeptic sees most often.

## While comparing options

For each option card in Section 5, state which loaded rule it meets or breaks. An option that breaks a rule can
still be recommended, but state which rule, why, and what it costs. Trade-offs rest on the stages, not taste.

## While writing

Apply the loaded stages while writing the code, not as an afterthought. When a stage's rule conflicts with an
agreed scenario or API, stop, add an Open Decision card to Section 5, and ask the user.

## Before showing a code step: run its stages

1. Go through the stages in skeptic's order (purpose, architecture, complexity, testability, unit tests,
   observability, comments, naming, conventions, hard rules, then async and SOLID when they apply).
2. For each stage, check this piece against its `SKILL.md` and references. Skip a stage only when it cannot apply.
3. Fix what fails within the agreed design. A fix that changes the agreed API or behavior is a decision trigger:
   stop and surface it in Section 5.
4. Record the stages checked and what each shaped inside the step's Build Tracker card (Section 6).

## When the closing review finds something

The closing full skeptic review in Section 7 should find little. For each finding, note whether:

- **A stage was not loaded or not run** for that kind of piece → propose updating the table above.
- **The stage has no rule for it** → propose adding a rule to that skeptic stage.

Change either only when the user agrees.
