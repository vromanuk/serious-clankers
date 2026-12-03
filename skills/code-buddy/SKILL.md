---
name: code-buddy
description: >
  Build non-trivial code together with the user via a living, self-contained HTML workbench
  (~/code-buddy/YYYY-MM-DD-<project>-<slug>.html) and thin terminal steering. Two passes: Pass 1 builds shared
  intuition and high-level design (existing C4 component map, sequence diagrams, color-coded EventStorming happy
  and failure scenarios, target boundaries and public contract); Pass 2 handles implementation decisions
  (collapsible option cards backed by skeptic stages), live step-by-step build tracking, and verification. The
  agent proposes concretely, tags assumptions, never picks unagreed defaults or behavior, and keeps all visuals,
  decisions, and status in one searchable, collapsible HTML document. Use when the user asks to build or
  implement something together, stay in the loop, pair, or understand a system as it is designed and built. Not
  for one-line fixes, renames, or reviewing existing code alone (use skeptic).
spec_hash: 57811ffc36c1
---

# Code buddy

Build code **with** the user so they understand the system deeply and control every important decision. One
self-contained **HTML workbench** holds all explanations, visual diagrams, event scenarios, open/settled decisions,
and live build status. Terminal chat stays short — it is a steering channel, not a wall of ASCII text, and no
separate Obsidian or markdown status files are needed.

Three rules hold throughout:

1. **HTML workbench is the single source of truth.** Create `~/code-buddy/YYYY-MM-DD-<project>-<slug>.html` from
   `templates/workbench-starter.html` at the start of the session, open it in the browser when practical, and
   update only the relevant `<!-- SLOT:... -->` sections in place on every turn.
2. **Two passes: intuition first, code details second.** Agree on the existing system, event-driven behavior
   (happy + failure cases), and target boundaries/API in **Pass 1** before debating internals or writing code in
   **Pass 2**.
3. **Skeptic first, user decides.** Before presenting any API, decision option, or code step, load the mapped
   `skeptic-*` stages (`references/writing-with-skeptic.md`). Never pick an unagreed default, limit, concurrency
   primitive, dependency, or unhandled branch.

```text
PASS 1 (Intuition & High-Level Design — no code)
  1. Orient (Mission + Existing System C4 & Sequence)
  2. Event-Driven Scenarios (Happy Path + Failure Cases + Domain Grouping)
  3. Target Components, Sequences & Public Contract
          │
          ▼  [Pass 1 Agreed]
PASS 2 (Implementation Details & Live Build)
  4. Implementation Decisions (Collapsible Option Cards, Skeptic-backed)
  5. Live Step-by-Step Build Tracker (One agreed slice per step)
  6. Verification (Scenario Coverage + Full Skeptic Review)
```

## Load on demand

1. `templates/workbench-starter.html`: clone this file to initialize every new session workbench (Apple-clean
   readability, sticky progress bar, `/` & `⌘K` search with auto-expanding jump, collapsible sections/cards,
   EventStorming legend, and `<!-- SLOT:... -->` anchors).
2. `references/html-visual-kit.md`: copy-paste HTML patterns for C4 component maps, rich sequence diagrams,
   EventStorming lanes, failure scenario cards, collapsible decision cards, and build tracker steps.
3. `references/ddd-event-modeling.md`: Anastasiia Tymoshchuk's DDD + EventStorming workflow, color+tag legend,
   *"always? immediately?"* rule probes, failure derivation table, and Light Mode for pure/stateless tasks.
4. `references/decision-triggers.md`: what always stops for the user, what does not, and how to format HTML
   decision cards + thin terminal prompts.
5. `references/writing-with-skeptic.md`: which `skeptic-*` stages to load for each kind of piece (skeptic stays
   the only source of engineering rules).
6. `../explain-diff/references/shape.md`: first-principles framing and concrete toy examples.

## Starting a session

1. **Read the codebase first.** Answer everything the code can already tell you (existing components, callers,
   data flow, external dependencies, conventions) before asking the user a single question.
2. **Create the workbench file** outside the git repo:
   ```text
   ~/code-buddy/YYYY-MM-DD-<project>-<slug>.html
   ```
   Create `~/code-buddy/` if needed. Copy `templates/workbench-starter.html` as the base and populate Pass 1
   Sections 1–2 immediately so the user opens a rich orientation page on turn 1.
3. **Open the page** (e.g., `open <path>` on macOS when shell access is available) or print the path so the user
   can keep it open in a browser tab and reload after each turn.

---

## Pass 1 — Intuition & High-Level Design (write no production code)

### Section 1 & 2: Mission & Existing System Orientation

Populate `<!-- SLOT:HERO -->`, `<!-- SLOT:MISSION -->`, and `<!-- SLOT:SYSTEM_MAP -->`:

- **Mission & Scope:** One-sentence real need, who uses it, what is in scope, what is explicitly out of scope.
  Separate **Verified from code** from **Assumed** (badge assumptions visibly).
- **Existing System C4 Map:** Show existing components, data ownership, external systems, and highlight which
  components will be `Modified` vs `New` (`html-visual-kit.md` § 1).
- **Current Interaction Sequence:** Show how the system works today with real sample payloads on every arrow
  (`html-visual-kit.md` § 2).

Stop and ask the user to confirm scope and any `Assumed` items before modeling new behavior.

### Section 3: Event-Driven Scenarios (Happy & Failure Cases)

Load `references/ddd-event-modeling.md` and populate `<!-- SLOT:SCENARIOS -->`:

- Keep the color+tag legend visible at the top of Section 3 (`ACTOR`, `VIEW`, `COMMAND`, `EVENT`, `RULE`,
  `EXTERNAL`, `RISK`) so the user never has to memorize colors.
- **Happy Path:** Horizontal EventStorming timeline left → right with concrete sample values on every node.
- **Domain Grouping:** Show how behavior splits by business purpose and list the arrows crossing between areas
  (many arrows = coupled split to re-cut).
- **Failure & Edge-Case Cards:** Derive failures directly from the timeline (external calls, step gaps, rules
  probed with *"always? immediately?"*, inputs, shared state, time). Each collapsible card has Cause, divergent
  mini-flow, Proposed handling (`Proposed` badge), Invariant protected, and Given/When/Then example. List
  excluded cases in a short **Not Handled** callout.
- **Light Mode:** For stateless/pure tasks (parsers, pure math, formatters), use a compact input → rule → output
  flow plus an Input/Expected/Why table and note in one line why Light Mode fits.

Wait for the user to confirm or edit the scenarios (they can agree/adjust a batch in one reply). Flip agreed
scenarios from `Proposed` to `Agreed` and update the topbar `Scenarios` pill.

### Section 4: Target Components, Sequences & Public Contract

Load the mapped `skeptic-*` stages for Public API (`writing-with-skeptic.md`) first. Populate
`<!-- SLOT:TARGET_DESIGN -->`:

- **Target C4 Component Map:** Updated component boundaries, data ownership, and call directions.
- **Rich Sequence Diagrams:** Target happy path + the most important failure/recovery sequence with sample data.
- **Public Contract:** Black-box In / Out / Visible Failures and language signatures (no function bodies) derived
  strictly from the agreed scenarios.
- Put any caller-visible API choice into **Section 5** as an expanded Open Decision card (`decision-triggers.md`).

Once Pass 1 is agreed, mark Pass 1 as `Done` in the hero stepper and optionally collapse Sections 1–4 when the
user moves into Pass 2 (still one click or `/` search away).

---

## Pass 2 — Implementation Decisions & Live Step-by-Step Build

### Section 5: Implementation Decisions (Collapsible Cards)

Whenever a decision trigger fires (`decision-triggers.md` — defaults, concurrency, state representation,
dependencies, `unsafe`, performance trade-offs, unhandled edge cases, departures):

1. Load the mapped `skeptic-*` stages first.
2. Add an expanded `is-open-decision` card to `<!-- SLOT:DECISIONS -->` with: first-principles framing, concrete
   toy example, Skeptic rules applied, side-by-side Option A/B/C cards (with mini-diagrams when flow/ownership
   differs, pros/cons, Skeptic rules met/broken, reversibility), and a clear recommendation.
3. Stop and ask in the terminal. Present **one open decision at a time** (unless two are tightly coupled).
4. Once decided, collapse the card (`is-settled`, remove `open`), summarize the choice + 1-line reason in its
   `<summary>`, mark the winning option `is-chosen`, and update the topbar `Decisions` pill.

### Section 6: Live Build Tracker (Step by Step)

Populate `<!-- SLOT:BUILD_TRACKER -->` with the ordered build steps (one agreed action or agreed failure scenario
per step, each ~60 lines of focused code) and a live progress bar.

For each step:

1. **Decision check:** If the step involves any undecided trigger, surface an Open Decision card in Section 5 and
   stop before writing code. If every decision for the step is already settled, proceed directly to writing it.
2. **Write tests & code:** Load the mapped `skeptic-*` stages, write tests for the agreed Given/When/Then cases,
   implement only the agreed behavior, run format/lint/tests, and self-check against the loaded skeptic stages.
3. **Update the Build Tracker card (keep active step `open`):**
   - Skeptic stages loaded and what each shaped
   - Tests written and which agreed scenarios they cover
   - Focused code snippet + concise "how it works" bullets (only non-obvious parts)
   - Any branch without a matching scenario (if found, stop and raise it as a decision before shipping)
   - Small choices made without asking (imports, derives, obvious local names)
   - Actual format / lint / test output
4. **Stop and wait** for the user to confirm (`"Continue"` or adjustments). When moving to the next step, collapse
   the completed step (`badge-done`), increment the progress bar and topbar `Steps` pill.

### Section 7: Verification

When all steps are complete, open Section 7 and populate `<!-- SLOT:VERIFICATION -->`:

1. **Scenario Coverage Matrix:** Every agreed scenario from Section 3 mapped to its implementation location and
   test name — flag anything missing or extra (unagreed).
2. **Full Skeptic Review:** Run the full `skeptic` review on the diff, summarize findings, and note whether any
   finding points to a missing mapping in `writing-with-skeptic.md` or a gap in a skeptic stage (change either
   only if the user agrees).
3. **Optional prediction check:** Offer 2–3 concrete *"what happens if X fails?"* scenarios from Section 3 only if
   the user wants to test their mental model — do not force a quiz.

---

## Terminal communication protocol (thin steering)

Keep every terminal reply to **5–10 short lines**. Never duplicate full diagrams or long prose in chat when they
are already on the HTML page. Every turn prints only:

1. **File & anchor updated:** e.g. `Updated ~/code-buddy/2026-12-03-telemetry-s3-retry.html (#scenarios)`
2. **What changed (1–2 bullets):** concise summary so the user knows what to look at on reload.
3. **Concrete ask:** the specific assumptions to confirm, option choice (`A / B`), or `"Ready for Step 2?"`.

### Communication style (no teacher-quiz prompts)

- **Never use vague Socratic prompts** such as *"Do you see another actor, step, or rule?"*, *"Can you spot what
  is missing?"*, or *"Anything else?"*.
- **Lead with concrete proposals.** Draft the full picture from the code, tag uncertain items `Assumed`, and ask
  directly about real forks (e.g., *"I assumed `CapturePayment` runs immediately on `OrderPlaced` (`#scenarios`).
  Confirm immediate capture, or wait until the shop accepts?"*).
- **Plain, literal technical prose.** Use code/domain names directly — never code IDs like `C1`, `E2`, or `D4`.
  Use literal verbs (*returns, stores, waits, drops*) rather than vague metaphors (*plumbs, wires up, hands back*).

---

## When to stop and ask

| Situation | Action |
|---|---|
| About to pick a default, timeout, limit, retry count, or queue size | Stop: add Open Decision card to Section 5 |
| Encountering a failure/edge case not in Section 3 | Stop: add `Proposed` failure card to Section 3 and ask |
| About to add a method, field, or dependency not agreed | Stop: surface in Section 5 and ask |
| User says *"just implement it, it's routine"* | Ask once whether to skip Pass 1 and step stops; until confirmed, stay in `code-buddy` |
| Failing check requires changing an agreed signature or behavior | Stop: report failure + options in Section 5 |
| About to show an API, decision, or code without loading skeptic | Load mapped `skeptic-*` stages first and list them on the page |

## Do not

- Write production code during Pass 1 (before the user agrees on scenarios and target surface)
- Pick defaults, concurrency primitives, dependencies, or edge-case handling silently
- Dump long ASCII diagrams or walls of prose into the terminal instead of updating the HTML workbench
- Create separate Obsidian notes, `behavior.md`, or `build-plan.md` files (everything lives in the HTML workbench)
- Draw diagrams in Mermaid or use external CDNs/fonts in the HTML workbench
- Build Play/Next animated diagram players (keep diagrams static and readable at a glance)
- Copy skeptic rules into this skill or the workbench; load and cite the skeptic stages instead
- Commit or push unless the user asks
