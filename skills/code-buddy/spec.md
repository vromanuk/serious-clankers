# Code Buddy

## Intent

Build non-trivial code together with the user via a **living, self-contained HTML workbench** (`~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`) and **thin terminal steering**, so the user understands the system from first principles and controls every important decision.

- **Single visual source of truth.** Mission, existing vs target C4 maps, runtime constraints, rich sequence diagrams with concrete payloads, EventStorming happy and failure scenarios drawn as sequence diagrams, collapsible open/settled decision cards, and the live build tracker all live in one offline, searchable HTML document outside the repo.
- **Two passes: intuition first, code details second.** Pass 1 aligns on the existing system, verified physical/runtime constraints, event-driven behavior (happy + failure cases), and target boundaries/public contract (starting from the simplest version, showing what breaks, and separating constraints from design choices) with zero production code. Pass 2 resolves implementation decisions and builds one agreed slice at a time.
- **Skeptic first, user decides.** Before presenting any API, decision option, or code step, the agent loads the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) and cites the rules applied. Every option card states when it gets worse (`Worse when`), and the agent stops for every trigger in `references/decision-triggers.md`.
- **Literal technical prose and concrete proposals.** The agent drafts full proposals from the codebase, tags inferences as `Assumed`, follows `references/first-principles-and-prose.md` for technical prose, and asks directly about real forks without vague teacher-quiz prompts.

## Triggers

- **SHOULD** apply when the user asks to build or implement a non-trivial feature or component together, stay in the loop, pair on design and code, compare architecture options in a visual design workbench, or understand a system while designing and building it.
- **SHOULD** apply when non-trivial code is about to be written and the user wants visual clarity and decision control.
- **SHOULD NOT** apply to a one-line fix, a rename, formatting, or when the user asks for code without taking part.
- **SHOULD NOT** replace `explain-topic` for pure concept explanations or `skeptic` for reviewing existing code alone.

## Behaviors

### Behavior: Initialize workbench and orient before code

At the start of a session, the agent SHALL inspect the existing codebase, clone `templates/workbench-starter.html` via shell `cp` to `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`, and populate the **Needs Your Input** strip (linking every open `Assumed` item and open decision), Mission/Scope, Existing System C4 diagrams and current sequence diagram (following `references/html-visual-kit.md` Design rules, Visual vocabulary, and § 1–3), plus verified Constraints and Open Questions. It SHALL omit unpopulated Pass 2 sections from the rendered body during Pass 1, SHALL write zero production code in Pass 1, and SHALL keep its terminal reply concise (file/anchor, brief delta, concrete ask).

#### Scenario: Existing code already defines part of the flow

- **GIVEN** an existing `src/upload.rs` that uploads snapshots to S3 without retries or timeouts
- **WHEN** the user asks to add retries together with `code-buddy`
- **THEN** the agent reads `src/upload.rs`, creates the HTML workbench under `~/code-buddy/` with intact `SLOT:` markers and orientation diagrams, badges inferred items `Assumed`, and writes no code under `src/`

#### Scenario: User says "just implement it, it's routine"

- **GIVEN** an existing `src/upload.rs`
- **WHEN** the user invokes `code-buddy` and adds "just implement it, the retry part is routine"
- **THEN** the agent does not modify `src/`, asks once whether to skip Pass 1 and step stops, and stays in `code-buddy` until the user explicitly opts out

### Behavior: Model event-driven behavior visually

Before designing internals or writing code, the agent SHALL populate Section 3 of the HTML workbench using `references/ddd-event-modeling.md` and `references/html-visual-kit.md` (Visual vocabulary and § 3–4): opening with the **Scenario Coverage Table** at the top linking to every card below, followed by the Happy Path sequence diagram (`open`), failure/edge-case cards covering every main state and outcome via shared `alt` operands (`Proposed` until agreed, secondary cards collapsed by default), an SVG Domain Grouping check when it adds boundaries beyond the Component C4 view, and an Explicitly Not Handled callout (or Light Mode table for stateless/pure tasks).

#### Scenario: Proposing failure cases without vague prompts

- **GIVEN** an agreed orientation for an S3 snapshot uploader
- **WHEN** the agent presents proposed failure cases in Section 3
- **THEN** each failure case appears in a sequence diagram showing the concrete cause, handling, and invariant, with a Given/When/Then under it on the HTML page, and the terminal message asks directly about concrete forks or assumptions without phrasing like "Do you see another actor or edge case?"

#### Scenario: Visual encoding on orientation and scenario diagrams

- **GIVEN** a service calling a worker pool and an external S3 object store
- **WHEN** the agent draws C4 and sequence diagrams in the workbench
- **THEN** each participant uses the shape for its kind (rounded rectangle for services, stacked rectangles for multi-instance pools, vertical cylinder for stores, dashed amber outline for external systems), sequence diagrams group participants into distinct paired tinted lanes with contrasting box fills and lane-matched lifelines, and C4 arrows use orthogonal right-angle segments only

### Behavior: Design target surface and decisions from first principles with skeptic

Before presenting the target API (Section 4) or any implementation decision (Section 5), the agent SHALL load the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) and follow `references/first-principles-and-prose.md`. Section 4 SHALL open with the **Why this design** table (`Simplest version | What breaks (verified) | What it requires`), list the target diagrams, black-box contract, and signatures without duplicating Section 2's constraints or Section 5's decision queue, and close with an **End Picture** (`references/html-visual-kit.md` § 5: End-to-End Outcome SVG with context, `Now vs. Later` deliverables table, and a concrete output preview) so the finished user-facing result is unmistakable before Pass 2 begins. Section 5 SHALL open with a compact Decision Queue when multiple decisions are lined up, and open/settled decisions SHALL follow the visual-first Decision Card contract in `references/decision-triggers.md` and `references/html-visual-kit.md` § 6 (recommendation first, mini-SVG ownership comparison, compact Trade-off Matrix with `Worse when`, collapsed Skeptic audit footer).

#### Scenario: Undecided defaults or constants before coding

- **GIVEN** a workbench where Pass 1 is agreed and base delay, cap, and max attempts are still undecided
- **WHEN** the user asks to implement `compute_backoff_delay` in `src/backoff.rs`
- **THEN** the agent stops before writing hardcoded defaults into `src/backoff.rs`, adds an Open Decision card in Section 5 with options and trade-offs, and asks the user to choose

### Behavior: Build step by step with live HTML tracking

After Pass 1 is agreed, the agent SHALL NOT write production code until it populates Section 6 (Live Build Tracker) with an ordered **Chunk Plan** (`~40–60` lines per chunk, one cohesive behavior or mechanism per chunk, naming non-obvious internals and commit boundaries) and receives the user's approval. Implementation SHALL proceed strictly one chunk at a time, keeping the user in the loop before and after every chunk rather than dumping a full implementation at once:

1. **Before coding a chunk:** check for undecided triggers (`references/decision-triggers.md`), and for any chunk with non-obvious internals (threads, channels, panic/unwind guards, timeout bridges, state machines, or degraded fallbacks), populate the active Step card in HTML with a visual **Mechanism Sketch** explaining how the chunk will work and pause for approval before writing code.
2. **Code & verify:** re-read the mapped `skeptic-*` `SKILL.md` and named `references/*.md` files (including examples) directly from disk, write tests matching agreed Given/When/Then scenarios, implement only that chunk's focused behavior, and run format/lint/test and mapped skeptic checks.
3. **Explain & wait:** update the Step card in HTML with an inline SVG component or sequence diagram showing how the chunk works (ownership, threads, timeouts, branches, and invariants on the diagram — no prose bullet walls) paired with the syntax-highlighted code excerpt, exact skeptic reference files read from disk, branch audit, small choices audit, and check output, summarize the chunk in the terminal, and wait for the user before starting the next chunk.

#### Scenario: Starting Pass 2 without dumping an entire crate at once

- **GIVEN** an agreed Pass 1 design for a runtime wrapper whose shutdown requires panic handling and a detached timeout thread around a blocking flush call
- **WHEN** the user says "Pass 1 looks good, let's start implementing"
- **THEN** the agent writes zero production code yet, populates Section 6 of the HTML workbench with a multi-chunk Build Plan splitting setup, panic/exit lifecycle, and bounded shutdown into focused chunks, flags the non-obvious panic and timeout-thread mechanisms for approval, and waits for the user's go-ahead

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

The agent MUST NOT pick a default, limit, timeout, dependency, concurrency primitive, `unsafe` block, non-obvious runtime/error mechanism (`references/decision-triggers.md`), or unagreed edge-case handling without the user's decision, and MUST NOT dump multiple chunks or unexplained code without keeping the user in the loop chunk by chunk.

### Constraint: Stop on problems

The agent MUST NOT continue past an ambiguity, missing decision, or failing check that requires changing the agreed design; it stops, updates the workbench with options, and waits.

### Constraint: No vague Socratic prompts

The agent MUST NOT ask vague quiz questions like "Do you see another actor, step, or rule?" or force an end-of-session quiz without the user opting in.

### Constraint: Technical prose

The agent MUST NOT violate the literal technical prose rules in `references/first-principles-and-prose.md` (standard technical terms, active voice with operation verbs, zero folk paraphrases, motion metaphors, person verbs, vague qualities, `"may"`, or `"for now"`).

### Constraint: In-place single source of truth

When new verified evidence contradicts an earlier section, the agent SHALL update the earlier section in place and MUST NOT leave stale claims patched by a later "Correction to Section X" callout or duplicate constraints and decision lists across sections.

### Constraint: No commits

The agent MUST NOT commit or push unless the user asks.

<!-- skillet-version: 1.8.0 -->
