# Code Buddy

## Intent

Build non-trivial code together with the user via a **living, self-contained HTML workbench** (`~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`) and **thin terminal steering**, so the user understands the system from first principles and controls every important decision.

- **Single visual source of truth.** Mission, existing vs target C4 maps, runtime constraints, rich sequence diagrams with concrete payloads, EventStorming happy and failure scenarios drawn as sequence diagrams, collapsible open/settled decision cards, and the live build tracker all live in one offline, searchable HTML document outside the repo.
- **Two passes: intuition first, code details second.** Pass 1 aligns on the existing system, verified physical/runtime constraints, event-driven behavior (happy + failure cases), and target boundaries/public contract (derived from naive → real, separating forced vs chosen) with zero production code. Pass 2 resolves implementation decisions and builds one agreed slice at a time.
- **Skeptic first, user decides.** Before presenting any API, decision option, or code step, the agent loads the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) and cites the rules applied. Every option card states when it gets worse (`Worse when`), and the agent stops for every trigger in `references/decision-triggers.md`.
- **Literal technical prose and concrete proposals.** The agent drafts full proposals from the codebase, tags inferences as `Assumed`, uses standard technical terms in the active voice with operation verbs (explaining the role first only for crate- or library-specific APIs), avoids "may" and vague qualities, and asks directly about real forks without vague teacher-quiz prompts.

## Triggers

- **SHOULD** apply when the user asks to build or implement a non-trivial feature or component together, stay in the loop, pair on design and code, or understand a system while designing and building it.
- **SHOULD** apply when non-trivial code is about to be written and the user wants visual clarity and decision control.
- **SHOULD NOT** apply to a one-line fix, a rename, formatting, or when the user asks for code without taking part.
- **SHOULD NOT** replace `explain-topic` for pure concept explanations or `skeptic` for reviewing existing code alone.

## Behaviors

### Behavior: Initialize workbench and orient before code

At the start of a session, the agent SHALL inspect the existing codebase, clone `templates/workbench-starter.html` via shell `cp` to `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`, and populate Mission/Scope, Existing System C4 diagrams at the System Context and Container levels plus a Component diagram for the container the change touches (following `c4model.com`: dashed container/system boundary, elements with name + type/technology + responsibility, and unidirectional labeled arrows directly between boxes) and current sequence diagram (inline SVG with actor lifelines, directional arrows, self-calls, and dashed returns — or a 4-column flow table for linear pipelines) with concrete sample values, plus verified Physical & Runtime Constraints. It SHALL write zero production code in Pass 1 and SHALL keep its terminal reply concise (file/anchor, brief delta, concrete ask).

#### Scenario: Existing code already defines part of the flow

- **GIVEN** an existing `src/upload.rs` that uploads snapshots to S3 without retries or timeouts
- **WHEN** the user asks to add retries together with `code-buddy`
- **THEN** the agent reads `src/upload.rs`, creates the HTML workbench under `~/code-buddy/` with intact `SLOT:` markers and orientation diagrams, badges inferred items `Assumed`, and writes no code under `src/`

#### Scenario: User says "just implement it, it's routine"

- **GIVEN** an existing `src/upload.rs`
- **WHEN** the user invokes `code-buddy` and adds "just implement it, the retry part is routine"
- **THEN** the agent does not modify `src/`, asks once whether to skip Pass 1 and step stops, and stays in `code-buddy` until the user explicitly opts out

### Behavior: Model event-driven behavior visually

Before designing internals or writing code, the agent SHALL populate Section 3 of the HTML workbench using `references/ddd-event-modeling.md` and draw every scenario as a UML sequence diagram (`references/html-visual-kit.md` § 3–4): the happy path as one sequence diagram with sample values and *"always? immediately?"* probes on rules, a domain grouping coupling check, failure/edge-case cards derived from external calls, step gaps, rules, inputs, shared state, and time that cover every main state and outcome without one diagram per state (cases diverging at the same step share one diagram as `alt` operands, a coverage table maps each outcome to its diagram; each case `Proposed` until agreed, with Cause, handling, Invariant, and Given/When/Then), and an Explicitly Not Handled callout (or Light Mode table for stateless/pure tasks).

#### Scenario: Proposing failure cases without vague prompts

- **GIVEN** an agreed orientation for an S3 snapshot uploader
- **WHEN** the agent presents proposed failure cases in Section 3
- **THEN** each failure case appears in a sequence diagram showing the concrete cause, handling, and invariant, with a Given/When/Then under it on the HTML page, and the terminal message asks directly about concrete forks or assumptions without phrasing like "Do you see another actor or edge case?"

### Behavior: Design target surface and decisions from first principles with skeptic

Before presenting the target API (Section 4) or any implementation decision (Section 5), the agent SHALL load the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) and follow `references/first-principles-and-prose.md`. Section 4 SHALL derive the target shape from naive → real and separate Forced vs Chosen before listing the black-box contract and signatures. Open decisions in Section 5 SHALL appear expanded with first-principles framing, toy data, Skeptic rules, side-by-side options (with mini-diagrams when flow/ownership differs, Pros/Cons, `Worse when`, Skeptic met/broken, reversibility), and a recommendation; once decided, they SHALL collapse to `is-settled` with the winning option marked `is-chosen`.

#### Scenario: Undecided defaults or constants before coding

- **GIVEN** a workbench where Pass 1 is agreed and base delay, cap, and max attempts are still undecided
- **WHEN** the user asks to implement `compute_backoff_delay` in `src/backoff.rs`
- **THEN** the agent stops before writing hardcoded defaults into `src/backoff.rs`, adds an Open Decision card in Section 5 with options and trade-offs, and asks the user to choose

### Behavior: Build step by step with live HTML tracking

After Pass 1 is agreed, the agent SHALL populate Section 6 (Live Build Tracker) with ordered steps. For each step, it SHALL check for undecided triggers first, write tests matching agreed Given/When/Then scenarios, implement focused code, run format/lint/test and mapped skeptic checks, update the step card with a "Where we are" locator, key technical invariants in literal prose, branch audit, small choices audit, and check output, and wait for the user before continuing.

#### Scenario: Unagreed branch discovered while coding

- **GIVEN** an existing state enum containing a `Closed` variant that was not covered in Section 3
- **WHEN** implementing a build step requires handling `Closed`
- **THEN** the agent stops before silently handling or swallowing `Closed` in code, adds a `Proposed` failure card to Section 3 (or Open Decision to Section 5), and waits for the user's call

### Behavior: Verify coverage and run closing skeptic review

When all build steps complete, the agent SHALL populate Section 7 with a Scenario Coverage Matrix mapping every agreed Section 3 scenario to its implementation location and test name, plus full `skeptic` review results noting whether any finding indicates a missing mapping in `references/writing-with-skeptic.md` or a gap in a skeptic stage.

#### Scenario: Final build step completes

- **GIVEN** all build steps in Section 6 are marked done
- **WHEN** the agent closes the session in Section 7
- **THEN** Section 7 lists every agreed Section 3 scenario mapped to code and test names (flagging any missing or unagreed behavior) and records the closing `skeptic` review outcome

## Constraints

### Constraint: Single offline HTML workbench outside the repo

The agent MUST store the workbench at `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html` outside the git repo unless the user explicitly asks otherwise, and MUST NOT pull external CDNs, fonts, or Mermaid, strip `SLOT:` markers during updates, or create separate markdown/Obsidian status files.

### Constraint: Thin terminal steering

The agent MUST NOT dump full ASCII diagrams or multi-page explanations into the terminal when updating the HTML workbench; terminal replies stay concise (updated path/anchor, brief delta, concrete decision or confirmation ask).

### Constraint: No unagreed decisions

The agent MUST NOT pick a default, limit, timeout, dependency, concurrency primitive, `unsafe` block, or unagreed edge-case handling without the user's decision.

### Constraint: Stop on problems

The agent MUST NOT continue past an ambiguity, missing decision, or failing check that requires changing the agreed design; it stops, updates the workbench with options, and waits.

### Constraint: No vague Socratic prompts

The agent MUST NOT ask vague quiz questions like "Do you see another actor, step, or rule?" or force an end-of-session quiz without the user opting in.

### Constraint: Technical prose

The agent MUST NOT replace standard technical terms (untrusted input, bound parameters, compile-time SQL literal, authentication, authorization, idempotency key) with folk paraphrases ("outside data", "developer-written text"), use motion metaphors ("travels", "hands back", "in flight") or person verbs ("asks", "knows", "lets"), use "may", use vague qualities ("locked down", "safe", "hardened"), or add temporary filler ("for now"). It writes in the active voice with the component, type, or function as the subject, uses operation verbs and standard technical terms (reserving role-first explanations for crate- or library-specific APIs), and uses "can", a noun phrase for limits, or the exact condition.

### Constraint: No commits

The agent MUST NOT commit or push unless the user asks.

<!-- skillet-version: 1.8.0 -->
