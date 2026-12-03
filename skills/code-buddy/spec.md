# Code Buddy

## Intent

Build non-trivial code together with the user via a **living, self-contained HTML workbench** (`~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`) and **thin terminal steering**, so the user understands the system visually and controls every important decision.

- **Single visual source of truth.** Explanations, existing vs target C4 component maps, rich sequence diagrams with sample values, color-coded EventStorming happy and failure scenarios (with an always-visible legend), collapsible open/settled decision cards, and the live build tracker all live in one offline, Apple-clean, searchable HTML document. No Obsidian status docs or separate markdown plans.
- **Two passes: intuition first, code details second.** Pass 1 aligns on the existing system, event-driven behavior (happy path + failure cases), and target boundaries/public contract with zero production code. Pass 2 resolves implementation decisions and builds one agreed slice at a time.
- **Skeptic first, user decides.** Before presenting any API, decision option, or code step, the agent loads the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) and cites the rules applied. The agent never picks unagreed defaults, limits, concurrency primitives, dependencies, or unhandled branches.
- **Concrete proposals, no vague quiz prompts.** The agent drafts full proposals from the codebase, tags inferences as `Assumed`, and asks directly about real forks — never vague teacher prompts like *"Do you see anything missing?"*.

## Triggers

- **SHOULD** apply when the user asks to build or implement a feature or component together, stay in the loop, pair, or understand a system while designing and building it.
- **SHOULD** apply when non-trivial code is about to be written and the user wants visual clarity and decision control.
- **SHOULD NOT** apply to a one-line fix, a rename, formatting, or when the user asks for code without taking part.
- **SHOULD NOT** replace `skeptic` for reviewing existing code alone.

## Behaviors

### Behavior: Initialize living HTML workbench and orient on existing system (Pass 1)

At the start of a session, the agent SHALL inspect the existing codebase, create a self-contained HTML workbench at `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html` cloned from `templates/workbench-starter.html` (with search, jump-to-paragraph, collapsible cards, and `<!-- SLOT:... -->` markers), and populate Mission/Scope plus an Existing System C4 component map and current sequence diagram with real example values. It SHALL write no production code in Pass 1 and SHALL keep its terminal reply concise (pointing to the file and section anchor).

#### Scenario: Existing code already defines part of the flow

- **WHEN** the user asks to add retries to an existing S3 uploader in `src/upload.rs`
- **THEN** the agent reads `src/upload.rs` and its callers, renders the existing component map and current sequence diagram in the HTML workbench outside the repo, tags inferred items `Assumed`, and writes no code under `src/`

#### Scenario: User says "just implement it, it's routine"

- **WHEN** the user invokes `code-buddy` and adds "just implement it, the retry part is routine"
- **THEN** the agent does not modify `src/`, asks once whether to skip Pass 1 and step stops, and stays in `code-buddy` until the user explicitly opts out

### Behavior: Model event-driven behavior visually (Pass 1)

Before designing internals or writing code, the agent SHALL populate Section 3 of the HTML workbench with the visible EventStorming legend (`ACTOR`, `VIEW`, `COMMAND`, `EVENT`, `RULE`, `EXTERNAL`, `RISK`), a horizontal happy-path timeline with concrete sample values, domain grouping showing cross-area arrows, and collapsible failure/edge-case cards derived from external systems, step gaps, rules, inputs, shared state, and time (each marked `Proposed` until agreed, with Cause, divergent flow, Invariant, and Given/When/Then).

#### Scenario: Proposing failure cases without vague prompts

- **WHEN** the agent presents proposed failure cases for an S3 snapshot upload
- **THEN** each failure card names the concrete cause, handling, invariant, and Given/When/Then in the HTML workbench, and the terminal message asks directly about concrete forks or assumptions without phrasing like "Do you see another actor or edge case?"

### Behavior: Design target surface and surface decisions with skeptic first

Before presenting the target API (Section 4) or any implementation decision (Section 5), the agent SHALL load the skeptic stages mapped in `references/writing-with-skeptic.md` and cite them on the HTML page. Open decisions SHALL appear expanded in Section 5 with first-principles framing, toy data, side-by-side options (pros, cons, skeptic rules met/broken, reversibility), and a recommendation. Once decided, the card SHALL collapse to a one-line summary with the winning option marked.

#### Scenario: Undecided defaults or constants before coding

- **WHEN** the user asks to implement `compute_backoff_delay` and the workbench still lists base delay, cap, or max attempts as undecided
- **THEN** the agent stops before writing hardcoded defaults into `src/backoff.rs`, adds an Open Decision card in Section 5 with options and trade-offs, and asks the user to choose

### Behavior: Build step by step with live HTML tracking (Pass 2)

After Pass 1 is agreed, the agent SHALL populate Section 6 (Live Build Tracker) with ordered steps and a progress bar. For each step, it SHALL stop for any undecided trigger, write tests matching agreed Given/When/Then scenarios, implement focused code, run checks (fmt/lint/test) and mapped skeptic checks, update the step card in the HTML workbench (collapsing completed steps and updating topbar counters), and wait for the user before continuing.

#### Scenario: Unagreed branch discovered while coding

- **WHEN** implementing a step reveals a case not covered in Section 3 (e.g., a call arriving after `close` started)
- **THEN** the agent stops before silently handling it, adds a `Proposed` failure card to Section 3 (or Open Decision to Section 5), and waits for the user's call

### Behavior: Verify coverage and run closing skeptic review

When all build steps complete, the agent SHALL populate Section 7 with a scenario-to-code/test coverage matrix and full `skeptic` review results, noting whether any finding indicates a missing mapping in `references/writing-with-skeptic.md` or a gap in a skeptic stage.

## Constraints

### Constraint: Single offline HTML workbench outside the repo

The agent MUST store the workbench at `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html` (outside the git repo unless the user explicitly asks otherwise), keep it self-contained with zero external CDNs/fonts/Mermaid, and preserve all `<!-- SLOT:... -->` markers during updates.

### Constraint: Thin terminal steering

The agent MUST NOT dump full ASCII diagrams or multi-page explanations into the terminal when updating the HTML workbench; terminal replies stay concise (updated path/anchor, brief delta, concrete decision or confirmation ask).

### Constraint: No unagreed decisions

The agent MUST NOT pick a default, limit, timeout, dependency, concurrency primitive, `unsafe` block, or unagreed edge-case handling without the user's decision.

### Constraint: Stop on problems

The agent MUST NOT continue past an ambiguity, missing decision, or failing check that requires changing the agreed design; it stops, updates the workbench with options, and waits.

### Constraint: No vague Socratic prompts

The agent MUST NOT ask vague quiz questions like "Do you see another actor, step, or rule?" or force an end-of-session quiz without the user opting in.

### Constraint: No commits

The agent MUST NOT commit or push unless the user asks.

<!-- skillet-version: 1.8.0 -->
