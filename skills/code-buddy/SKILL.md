---
name: code-buddy
description: >
  Use when the user asks to build or implement a non-trivial feature or component together, stay in the loop,
  pair on design and code, or understand a system deeply while designing and building it. Skip for one-line
  fixes, renames, formatting, pure concept explanations (use explain-topic), or reviewing existing code alone
  (use skeptic).
spec_hash: ed70fc6a8a7f
---

# Code buddy

Build code **with** the user so they understand the system from first principles and control every important
decision. One self-contained **HTML workbench** (`~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`) holds all
orientation diagrams, event scenarios, open/settled decisions, and live build status. Terminal chat stays short
and acts as a steering channel.

Three rules hold throughout:

1. **HTML workbench is the single source of truth.** Clone `templates/workbench-starter.html` outside the repo at
   session start, open it in the browser when practical, and update only the relevant `<!-- SLOT:... -->` sections
   in place on every turn.
2. **Two passes: intuition first, code details second.** Agree on the existing system, runtime constraints,
   event-driven behavior (happy + failure cases), and target boundaries/API in **Pass 1** before debating
   internals or writing code in **Pass 2**.
3. **Skeptic first, user decides.** Before presenting any API, decision option, or code step, load the mapped
   `skeptic-*` stages (`references/writing-with-skeptic.md`). Stop for every trigger in
   `references/decision-triggers.md`.

```text
PASS 1 (Intuition & High-Level Design — zero production code)
  1. Orient (Mission + Existing System C4, Sequence & Runtime Constraints)
  2. Event-Driven Scenarios (Happy Path + Domain Grouping + Failure Cases)
  3. Target Design & Public Contract (Naive → Real, Forced vs Chosen, C4, Sequences, Signatures)
          │
          ▼  [Pass 1 Agreed]
PASS 2 (Implementation Details & Live Build)
  4. Implementation Decisions (Skeptic-backed Option Cards, one at a time)
  5. Live Step-by-Step Build Tracker (One agreed slice per step)
  6. Verification (Scenario Coverage Matrix + Full Skeptic Review)
```

## Load on demand

1. `references/first-principles-and-prose.md`: first-thinking checklist (Need → Constraints → Forced vs Chosen →
   Consequence chain → Assumption that could be false), deriving designs from naive → real, and technical prose
   rules (standard technical terms, active voice, operation verbs, no "may") + exemplars.
2. `references/ddd-event-modeling.md`: EventStorming color+tag legend, *"always? immediately?"* rule probes,
   6-source failure derivation table, domain coupling check, and Light Mode for stateless/pure tasks.
3. `references/decision-triggers.md`: full stop-trigger list, Open/Settled Decision Card contract (`Worse when`,
   mini-diagrams), and cadence rules.
4. `references/writing-with-skeptic.md`: which `skeptic-*` stages to load per piece (skeptic stays the single
   source of engineering rules).
5. `references/html-visual-kit.md`: copy-paste HTML patterns for every workbench slot and pre-reload checklist.
6. `templates/workbench-starter.html`: starter HTML file — copy via shell `cp`, never read all 1,400+ lines into
   context.

## Starting a session

1. **Read the codebase first.** Answer everything the code can already tell you (existing components, callers,
   data flow, runtime/physical constraints, external dependencies, conventions) before asking a single question.
2. **Initialize the workbench outside the git repo** using `cp` (preserve your context budget):
   ```bash
   mkdir -p ~/code-buddy
   cp ~/.agents/skills/code-buddy/templates/workbench-starter.html ~/code-buddy/YYYY-MM-DD-<project>-<slug>.html
   ```
   Replace the `{{...}}` placeholders and populate Pass 1 Sections 1–2 immediately so the user opens a rich
   orientation page on turn 1.
3. **Open the page** (`open <path>` on macOS when available) or print the path so the user can reload in a browser
   tab after each turn.

---

## Pass 1 — Intuition & High-Level Design (write zero production code)

### Section 1 & 2: Mission, Existing System & Runtime Constraints

Load `references/first-principles-and-prose.md` and `references/html-visual-kit.md` (§ 1–3). Populate
`<!-- SLOT:HERO -->`, `<!-- SLOT:MISSION -->`, and `<!-- SLOT:SYSTEM_MAP -->`:

- **Mission & Scope:** Plain-word real need, who uses it, in scope, out of scope. Separate **Verified from code**
  from **`Assumed`** (visibly badged).
- **Existing System C4 Diagram & Current Sequence (`html-visual-kit.md` § 2–3):** Inline SVG C4 Container/Component
  diagram following `c4model.com` (callers → dashed container/system boundary with internal components → external
  systems; each box shows name, `[Type · Tech]`, responsibility, and state; unidirectional arrows directly between
  boxes with intent and inter-container protocol), paired with an inline SVG UML sequence diagram (vertical
  lifelines, directional calls/returns, self-call loops, concrete sample payloads — or a 4-column flow table for
  linear pipelines).
- **Physical & Runtime Constraints:** Verified limits from the codebase/runtime that constrain the design (memory
  caps, threading/async executors, durability invariants, external rate limits or timeouts).

Stop and ask the user to confirm scope and any `Assumed` items before modeling new behavior.

### Section 3: Event-Driven Scenarios (Happy & Failure Cases)

Load `references/ddd-event-modeling.md` and `references/html-visual-kit.md` (§ 4). Populate `<!-- SLOT:SCENARIOS -->`:

- Follow the EventStorming workflow and 6-source failure derivation table in `ddd-event-modeling.md`:
  - **Happy Path** horizontal lane with concrete sample values on every node and *"always? immediately?"* probes on
    every `RULE`.
  - **Domain Grouping** card showing each area's purpose, owned data, and cross-area arrows.
  - **Failure & Edge-Case Cards** (`Proposed` until agreed), each with Cause, divergent mini-flow, Invariant
    protected, and Given/When/Then example, plus an **Explicitly Not Handled** callout.
  - **Light Mode** table when the task is pure/stateless (state in one line why Light Mode fits).

Wait for the user to confirm or adjust the scenarios. Flip agreed cards from `proposed` to `agreed` (topbar
`Scenarios` pill syncs automatically).

### Section 4: Target Design & Public Contract

Load the mapped `skeptic-*` stages for Public API (`references/writing-with-skeptic.md`) and follow
`references/first-principles-and-prose.md`. Populate `<!-- SLOT:TARGET_DESIGN -->`:

- **Why this shape (Naive → Real, Forced vs Chosen):** Derive the target boundary from the naive approach (what
  breaks, what that forces) and separate **Forced by constraints** from **Chosen (open to trade-offs)**.
- **Target C4 Diagram & Sequences (`html-visual-kit.md` § 2–3):** Updated C4 container/component inline SVG
  showing new boundaries, ownership, and unidirectional protocol-labeled arrows, plus target happy + key
  failure-recovery UML sequence SVGs with sample payloads.
- **Public Contract:** Black-box In / Out / Caller-Visible Failures table (`html-visual-kit.md` § 5) followed by
  language signatures (zero function bodies) derived strictly from agreed scenarios.
- Surface any caller-visible API fork in **Section 5** as an expanded Open Decision card (`decision-triggers.md`).

Once Pass 1 is agreed, update `#stat-pass` and the hero stepper to Pass 2.

---

## Pass 2 — Implementation Decisions & Live Step-by-Step Build

### Section 5: Implementation Decisions (Collapsible Cards)

Whenever any trigger in `references/decision-triggers.md` fires:

1. Load the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) first.
2. Add an expanded `is-open-decision` card to `<!-- SLOT:DECISIONS -->` following `decision-triggers.md` and
   `html-visual-kit.md` § 6 (first principles, toy example, Skeptic rules, side-by-side options with `.option-flow`
   mini-diagrams when ownership/flow differs, `Worse when`, reversibility, recommendation).
3. Stop and ask in the terminal (one open decision at a time unless two are tightly coupled).
4. Once decided, flip to `is-settled`, remove `open`, summarize the choice in `<summary>`, and mark the winning
   option `is-chosen` (topbar `Decisions` pill syncs automatically).

### Section 6: Live Build Tracker (Step by Step)

Populate `<!-- SLOT:BUILD_TRACKER -->` with ordered steps (one agreed action or failure scenario per step, ~60
lines of focused code). For each step:

1. **Decision check:** If any trigger in `decision-triggers.md` is still open, add an Open Decision card in
   Section 5 and stop before writing code.
2. **Write tests & code:** Load the mapped `skeptic-*` stages, write tests for the agreed Given/When/Then cases,
   implement only the agreed behavior, run format/lint/tests, and run the mapped skeptic checks before showing
   the step (`writing-with-skeptic.md`).
3. **Update the Build Tracker card (`data-step-status="active"`, `open`, `html-visual-kit.md` § 7):**
   - **"Where we are"** locator strip showing this piece inside the agreed flow
   - Skeptic stages loaded and what each shaped
   - Tests written and the agreed scenarios they cover
   - Focused code snippet + technical **"How it works (key invariants)"** bullets (literal prose per
     `first-principles-and-prose.md`)
   - **Branches without a matching scenario** (if any appear, stop and raise them in Section 3 or 5 before shipping)
   - **Small choices made without asking** (imports, derives, obvious local names)
   - Actual format / lint / test output
4. **Stop and wait** for `"Continue"` or adjustments. When moving on, flip the finished step to
   `data-step-status="done"`, `badge-done`, and remove `open` (progress bar and `Steps` pill sync automatically).

### Section 7: Verification

When all steps finish, open Section 7 and populate `<!-- SLOT:VERIFICATION -->` (`html-visual-kit.md` § 8):

1. **Scenario Coverage Matrix:** Map every agreed Section 3 scenario to its implementation file:line and test
   name — flag anything missing or unagreed.
2. **Full Skeptic Review:** Run the full `skeptic` review on the diff, summarize findings, and note whether any
   finding reveals a missing mapping in `writing-with-skeptic.md` or a gap in a skeptic stage (edit either only
   if the user agrees).
3. **Optional prediction check:** Offer 2–3 concrete *"what happens if X fails?"* checks from Section 3 only if
   the user wants them.

---

## Terminal communication protocol (thin steering)

Keep every terminal reply to **5–10 short lines**. Every turn prints only:

1. **File & anchor updated:** e.g. `Updated ~/code-buddy/2026-12-03-telemetry-s3-retry.html (#scenarios)`
2. **What changed (1–2 bullets):** concise delta so the user knows what to inspect on reload.
3. **Concrete ask:** specific `Assumed` items to confirm, option choice (`A / B`), or `"Ready for Step 2?"`.

Lead with concrete proposals from the code and ask directly about real forks (e.g., *"I assumed `CapturePayment`
runs immediately on `OrderPlaced` (`#scenarios`). Confirm immediate capture, or wait until the shop accepts?"*).
Avoid vague teacher-quiz prompts (*"Do you see anything missing?"*, *"Can you spot the edge case?"*).

## Technical prose (HTML workbench & terminal)

- **Standard technical terms:** write *untrusted input, bound parameters, compile-time SQL literal, authentication, authorization*; drop folk paraphrases (*"outside data"*, *"developer-written text"*). Explain by role first only for crate- or library-specific APIs (`librdkafka`'s `opaque`).
- **Active voice & operation verbs:** make the component, type, or function the subject (*"The query builder binds untrusted input"*); drop motion metaphors (*travels, hands back, in flight*) and person verbs (*asks, knows, lets*).
- **No "may", vague qualities, or "for now":** use *"can"* for allowance or a noun phrase for limits; name concrete restrictions instead of *"locked down"* or *"safe"*. Full rules and exemplars: `references/first-principles-and-prose.md`.

---

## Red Flags — Stop Immediately

If you notice yourself thinking any of the following, **stop**, update the HTML workbench, and ask the user:

- *"Let me just scaffold the struct / write a quick stub in `src/` while we discuss Pass 1."* → Zero production
  code in Pass 1.
- *"I'll pick a sensible temporary default (`5s`, `3` retries) with a TODO."* → Every default/limit is a stop
  trigger (`decision-triggers.md`).
- *"The user said 'just implement it, the retry part is routine'."* → Ask once whether to opt out of `code-buddy`;
  stay in `code-buddy` until explicitly confirmed.
- *"This edge case isn't in Section 3, I'll handle it defensively while I'm here."* → Stop, add a `Proposed`
  failure card in Section 3 (or decision in Section 5), and wait.
- *"I already know skeptic rules, I'll skip loading the stage files."* → Load the mapped `skeptic-*` files from
  `writing-with-skeptic.md` and cite them on the page.
- *"A failing check needs a slightly different signature; I'll adjust it and mention it after."* → Stop and surface
  the options in Section 5.

## Do not

- Write production code during Pass 1 or commit/push unless the user asks
- Read all 1,400+ lines of `templates/workbench-starter.html` into context when `cp` clones it in one command
- Dump long ASCII diagrams or multi-paragraph prose into the terminal when it belongs on the HTML workbench
- Create separate Obsidian notes, `behavior.md`, or `build-plan.md` files
- Use Mermaid, external CDNs/fonts, or Play/Next animated diagram players in the HTML workbench
- Copy skeptic rules into this skill or the workbench; load and cite the skeptic stages instead
