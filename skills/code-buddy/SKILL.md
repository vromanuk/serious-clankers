---
name: code-buddy
description: >
  Use when the user asks to build or implement a non-trivial feature or component together, stay in the loop,
  pair on design and code, compare architecture options in a visual design workbench, or understand a system
  deeply while designing and building it. Skip for one-line fixes, renames, formatting, pure concept
  explanations (use explain-topic), or reviewing existing code alone (use skeptic).
spec_hash: 6d19744b29a9
---

# Code buddy

Build code **with** the user so they understand the system from first principles and control every important
decision. One self-contained **HTML workbench** (`~/code-buddy/YYYY-MM-DD-<project>-<slug>.html`) holds all
orientation diagrams, event scenarios, open/settled decisions, and live build status. Terminal chat stays short
and acts as a steering channel.

Three rules hold throughout:

1. **HTML workbench is the single source of truth.** Clone `templates/workbench-starter.html` outside the repo at
   session start, open it in the browser when practical, and update the relevant `<!-- SLOT:... -->` sections in
   place on every turn. When new verified evidence contradicts an earlier section, update that earlier section in
   place instead of adding a later "Correction to Section X" patch.
2. **Two passes: intuition first, code details second.** Agree on the existing system, runtime constraints,
   event-driven behavior (happy + failure cases), and target boundaries/API in **Pass 1** before debating
   internals or writing code in **Pass 2**.
3. **Skeptic first, user decides.** Before presenting any API, decision option, or code step, load the mapped
   `skeptic-*` stages (`references/writing-with-skeptic.md`). Stop for every trigger in
   `references/decision-triggers.md`.

```text
PASS 1 (Intuition & High-Level Design — zero production code)
  1. Orient (Mission + Existing System C4 Context & Container, Sequence & Runtime Constraints)
  2. Event-Driven Scenarios (Happy Path + Domain Grouping + Failure Cases)
  3. Target Design & Public Contract (Why this design, C4, Sequences, Signatures, End Picture)
          │
          ▼  [Pass 1 Agreed]
PASS 2 (Implementation Details & Chunk-by-Chunk Build)
  4. Implementation Decisions (Visual-First Option Cards, one at a time)
  5. Live Build Tracker (Step 0 Chunk Plan → Pre-Code Mechanism Preview → One small chunk at a time)
  6. Verification (Scenario Coverage Matrix + Full Skeptic Review)
```

## Load on demand

1. `references/first-principles-and-prose.md`: first-thinking checklist (Need → Constraints → Design Choices →
   Consequence chain → Assumption that could be false), starting from the simplest version and showing what breaks,
   and technical prose rules (standard technical terms, active voice, operation verbs, no "may") + exemplars.
2. `references/ddd-event-modeling.md`: EventStorming vocabulary mapped onto sequence-diagram elements, *"always?
   immediately?"* rule probes, 6-source failure derivation table, domain coupling check, and Light Mode for
   stateless/pure tasks.
3. `references/decision-triggers.md`: full stop-trigger list, Open/Settled Decision Card contract (`Worse when`,
   mini-diagrams), and cadence rules.
4. `references/writing-with-skeptic.md`: which `skeptic-*` stages to load per piece (skeptic stays the single
   source of engineering rules).
5. `references/html-visual-kit.md`: shared visual vocabulary (shapes by kind, semantic state colors, paired group
   lanes, orthogonal arrows), C4 and sequence diagram recipes, slot DOM class/attribute contracts, and the
   pre-reload validation checklist.
6. `templates/workbench-starter.html`: starter HTML file — copy via shell `cp`, never read the full template into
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

Load `references/first-principles-and-prose.md` and `references/html-visual-kit.md` (Design rules, Visual vocabulary,
§ 1–3). Populate `<!-- SLOT:HERO -->`, `<!-- SLOT:MISSION -->`, and `<!-- SLOT:SYSTEM_MAP -->`, and omit unpopulated
Pass 2 sections (Build Tracker, Verification) from the rendered body during Pass 1:

- **Hero & Needs Your Input strip:** One quiet status line in the Hero (`Pass 1 · Design · N open · M assumed`) plus
  a compact **Needs Your Input** action strip directly below the Hero linking to every open `Assumed` item and open
  decision waiting on the user.
- **Mission & Scope:** Plain-word real need, who uses it, in scope, out of scope. Separate **Verified from code**
  from **`Assumed`** (visibly badged).
- **Existing System C4 Diagrams & Current Sequence (`html-visual-kit.md` Visual vocabulary, § 2–3):** System Context,
  Container, and touched Component C4 SVGs paired with a current-flow sequence SVG (or 4-column flow table for linear
  pipelines), with concrete sample values.
- **Constraints & Open Questions (`html-visual-kit.md` § 1):** Verified limits from the codebase/runtime alongside
  open questions, plus a visual consequence chain when one root constraint drives multiple downstream requirements.

Stop and ask the user to confirm scope and any `Assumed` items before modeling new behavior.

### Section 3: Event-Driven Scenarios (Happy & Failure Cases)

Load `references/ddd-event-modeling.md` and `references/html-visual-kit.md` (Visual vocabulary, § 3–4). Populate `<!-- SLOT:SCENARIOS -->`:

- Model with the EventStorming workflow and 6-source failure derivation table in `ddd-event-modeling.md`, and draw
  every scenario using the § 3–4 sequence recipe and overview-first layout:
  - **Scenario Coverage Table at the TOP of Section 3** with jump links to every scenario card below.
  - **Happy Path** sequence diagram (`open` by default) with concrete payloads and *"always? immediately?"* probes.
  - **Failure & Edge-Case Cards** (`Proposed` until agreed; collapse secondary/agreed cards by default so readers
    scan the coverage table first and expand details on demand) + **Explicitly Not Handled** callout (or **Light Mode**
    table when stateless/pure, with a one-line rationale).
  - **Domain Grouping** inline SVG only when boundaries differ from the Component C4 view.

Wait for the user to confirm or adjust the scenarios. Flip agreed cards from `proposed` to `agreed` and refresh the
**Needs Your Input** strip.

### Section 4: Target Design & Public Contract

Load the mapped `skeptic-*` stages for Public API (`references/writing-with-skeptic.md`) and follow
`references/first-principles-and-prose.md`. Populate `<!-- SLOT:TARGET_DESIGN -->`:

- **Why this design (`html-visual-kit.md` § 1):** Compact 3-column table (`Simplest version | What breaks (verified) | What it requires`) linking each open trade-off directly to Section 5 without repeating Section 2's constraints or Section 5's queue.
- **Target C4 Diagrams & Sequences (`html-visual-kit.md` Visual vocabulary, § 2–3):** Redraw altered C4 levels with
  new and modified elements marked, plus target happy and key failure-recovery sequence SVGs with sample payloads.
- **Public Contract:** Black-box In / Out / Caller-Visible Failures table (`html-visual-kit.md` § 5) followed by
  language signatures (zero function bodies) derived strictly from agreed scenarios.
- **End Picture (`html-visual-kit.md` § 5):** Close Pass 1 with a visual End-to-End Outcome SVG (trigger → system in
  action → tangible outputs and how you inspect them, with context), a `Now vs. Later` deliverables table, and one
  concrete output preview so what exists when done is unmistakable before coding starts.
- Surface any caller-visible API fork in **Section 5** (`decision-triggers.md`).

Once Pass 1 is agreed, update the Hero status line to Pass 2 and open Sections 6–7 as they populate.

---

## Pass 2 — Implementation Decisions & Live Step-by-Step Build

### Section 5: Implementation Decisions (Visual-First Cards)

Whenever any trigger in `references/decision-triggers.md` fires:

1. Load the mapped `skeptic-*` stages (`references/writing-with-skeptic.md`) first.
2. Keep a compact **Decision Queue** table at the top of `<!-- SLOT:DECISIONS -->` when multiple decisions are lined
   up, and add one expanded `is-open-decision` card following the visual-first contract in
   `references/decision-triggers.md` and `references/html-visual-kit.md` § 6 (recommendation first, compact constraint
   & toy example, mini-SVG ownership comparison, compact Trade-off Matrix with `Worse when`, collapsed Skeptic audit
   footer).
3. Stop and ask in the terminal (one open decision at a time unless two are tightly coupled).
4. Once decided, settle and collapse the card per `references/decision-triggers.md` and update the **Needs Your Input**
   strip.

### Section 6: Live Build Tracker (Chunk by Chunk — User Always in the Loop)

Never dump a full crate, struct, or multi-mechanism implementation at once. Build strictly one small, explainable
chunk at a time (`~40–60` lines, one cohesive behavior or mechanism per chunk) and keep the user in the loop before
and after every chunk:

#### Step 0: Detailed Chunk Plan in HTML (zero code yet)

Before writing the first line of Pass 2 production code, remove `.is-unpopulated` on `#build-tracker` and populate
`<!-- SLOT:BUILD_TRACKER -->` with an ordered **Chunk Plan** table (`html-visual-kit.md` § 7):
`Step | Mechanism / scenario | Files | Non-obvious internals | Commit boundary`.
Stop and wait for the user to approve or adjust the Chunk Plan before starting Step 1.

#### For each chunk (strictly one at a time)

1. **Decision & mechanism check (before coding):** Check every trigger in `decision-triggers.md` (including
   non-obvious runtime/error mechanisms such as `catch_unwind` vs. `Drop` guard, detached timeout threads, deadline
   budget splits, or invariant-weakening fallbacks). For any chunk with non-obvious internals, add a visual
   **Mechanism Sketch** to the active Step card in HTML explaining how the chunk will work, surface any internal
   choice, and wait for `"Go"` before writing code. *(Trivial wiring chunks skip the preview.)*
2. **Load skeptic from disk, test & implement:** Re-read each mapped `skeptic-*` `SKILL.md` **and** its named
   `references/*.md` files (including examples) directly from disk (`writing-with-skeptic.md`) — never from memory
   or compacted summaries. Write tests for the chunk's agreed Given/When/Then cases, implement only this chunk, and
   run format, lint, tests, and mapped skeptic checks.
3. **Explain the chunk visually in HTML & terminal (`data-step-status="active"`, `open`, `html-visual-kit.md` § 7):**
   - **"Where we are"** locator strip
   - Inline SVG **component diagram** (for ownership/boundaries) or **sequence diagram** (for threads, calls, timeouts,
     and branches, with `{invariants}` directly on the diagram — no prose *"How it works"* bullet walls)
   - Focused syntax-highlighted `<pre><code class="lang-...">` excerpt paired with the diagram
   - Exact `skeptic-*` reference files read from disk and what each shaped
   - Tests written and the agreed scenarios they cover
   - **Branches without a matching scenario** (if any appear, stop and raise them in Section 3 or 5 before shipping)
   - **Small choices made without asking** (imports, derives, obvious local names)
   - Actual format / lint / test output
   - Short terminal summary explaining what this chunk does and why, asking `"Ready for Step N+1?"`
4. **Stop and wait** for `"Continue"` or adjustments before starting the next chunk. When moving on, flip the
   finished step to `data-step-status="done"`, `badge-done`, and remove `open` (progress bar and sidebar step count
   sync automatically).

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

Follow the literal technical prose rules and exemplars in `references/first-principles-and-prose.md` across both the HTML workbench and terminal replies.

---

## Red Flags — Stop Immediately

If you notice yourself thinking any of the following, **stop**, update the HTML workbench, and ask the user:

- *"Let me just scaffold the struct / write a quick stub in `src/` while we discuss Pass 1."* → Zero production
  code in Pass 1.
- *"Pass 1 is agreed, I'll start coding Step 1 right away and add the HTML Build Tracker later."* → Populate the
  detailed **Chunk Plan** in Section 6 of the HTML workbench and get approval before writing any code.
- *"All of this struct is ~100 lines, I'll implement it in one step."* → Split into focused `~40–60` line chunks
  (one behavior or mechanism per chunk) and stop after each chunk.
- *"This `catch_unwind` / helper thread / `mpsc::recv_timeout` / fallback branch is just an internal detail."* →
  Show a Pre-Code **Mechanism Sketch** in the Step card (and options in Section 5 if alternatives exist) before
  writing code — never throw unexplained mechanics at the user.
- *"We paused for reviews or renames, so we're out of the HTML Build Tracker loop now."* → Update the active Step
  card in HTML after every code chunk even in long or compacted sessions.
- *"I'll pick a sensible temporary default (`5s`, `3` retries) with a TODO."* → Every default/limit is a stop
  trigger (`decision-triggers.md`).
- *"The user said 'just implement it, the retry part is routine'."* → Ask once whether to opt out of `code-buddy`;
  stay in `code-buddy` until explicitly confirmed.
- *"This edge case isn't in Section 3, I'll handle it defensively while I'm here."* → Stop, add a `Proposed`
  failure card in Section 3 (or decision in Section 5), and wait.
- *"I already know skeptic rules (or read them before compaction), I'll skip reading the files."* → Re-read every
  mapped `skeptic-*` `SKILL.md` and `references/*.md` (including examples) from disk (`writing-with-skeptic.md`)
  and cite the exact files loaded.
- *"A failing check needs a slightly different signature; I'll adjust it and mention it after."* → Stop and surface
  the options in Section 5.

## Do not

- Write production code during Pass 1 or commit/push unless the user asks
- Read the full `templates/workbench-starter.html` into context when `cp` clones it in one command
- Dump long ASCII diagrams or multi-paragraph prose into the terminal when it belongs on the HTML workbench
- Create separate Obsidian notes, `behavior.md`, or `build-plan.md` files
- Use Mermaid, external CDNs/fonts, or Play/Next animated diagram players in the HTML workbench
- Copy skeptic rules into this skill or the workbench; load and cite the skeptic stages instead
- Leave stale claims in earlier sections patched by a later "Correction to Section X" callout, or duplicate constraint/decision lists across sections
