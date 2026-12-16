# HTML Visual Kit (Code Buddy Workbench)

## Contents

- [Design rules](#design-rules)
- [Visual vocabulary (shapes and colors)](#visual-vocabulary-shapes-and-colors)
- [1. Constraints, Consequence Chains & Why This Design](#1-constraints-consequence-chains--why-this-design)
- [2. C4 Diagrams (System Context, Container, Component)](#2-c4-diagrams-system-context-container-component)
- [3. Sequence Diagram (UML Lifelines vs. Flow Table)](#3-sequence-diagram-uml-lifelines-vs-flow-table)
- [4. Scenario Cards: Happy Path, Domain Grouping & Failure Cases](#4-scenario-cards-happy-path-domain-grouping--failure-cases)
- [5. Public Contract & End Picture](#5-public-contract--end-picture)
- [6. Visual-First Decision Card (Open & Settled)](#6-visual-first-decision-card-open--settled)
- [7. Live Build Tracker (Chunk Plan, Pre-Code Preview & Step Cards)](#7-live-build-tracker-chunk-plan-pre-code-preview--step-cards)
- [8. Verification (Scenario Coverage Matrix & Skeptic Review)](#8-verification-scenario-coverage-matrix--skeptic-review)
- [Validation checklist](#validation-checklist)

This file specifies the visual vocabulary, diagram rules, and short DOM contracts (exact classes and `data-*`
attributes that `templates/workbench-starter.html` styles and reads via inline JS) for every `<!-- SLOT:... -->`
section. Every CSS class named below is already defined in the starter template — avoid ad-hoc inline styles when
a class exists, and never pull external fonts, scripts, or Mermaid.

---

## Design rules

- **Quiet Neutral Technical readability:** soft warm-neutral canvas (`#f7f6f3`), crisp white content surfaces (`#ffffff`), charcoal ink (`#1d1d1f` / `#424245`), quiet `1px` hairline borders, flat cards without heavy drop shadows, and a single calm accent (`#0066cc`).
- **Safari-Reader deference (content leads, chrome recedes):**
  - Omit cluttered sticky dashboard topbars, repeated pass steppers, and Pass 1 / Pass 2 divider banners; keep one quiet status line in the Hero (`Pass 1 · Design · N open · M assumed`).
  - Render top-level sections as clean typographic `<h2>` headings with generous whitespace and hairline rules on one continuous reading sheet; reserve card boxes for collapsible Scenario, Decision, and Step items and `.diagram-frame` containers.
  - Omit unpopulated Pass 2 sections (Build Tracker, Verification) from the rendered page body during Pass 1, showing them once Pass 2 starts.
  - Give the left sidebar sub-navigation listing individual scenario titles, decisions, and build steps with quiet status dots, plus unobtrusive Reader controls in the sidebar footer (Focus mode hiding the sidebar, `A− / A+` text size, and Light / Warm Paper / Dark theme toggle).
- **Needs Your Input strip:** place one compact action strip directly below the Hero linking directly to every `Assumed` item and `Open` decision currently waiting on the user so nothing is scattered across sections.
- **Typography:** `17px` `SF Pro` system sans (`-apple-system`), `1.58` line height, `65ch` prose measure (diagrams, matrices, and option grids expand up to `1040px`), regular (`400`) body and semibold (`600`) headings without thin/ultralight weights, tabular numerals in tables, and `SF Mono` (`ui-monospace`) for code and payloads.
- **Color discipline:** reserve color for interactive focus, status badges, and semantic diagram lanes/states so diagrams stand out on a calm neutral stage.
- **Static and readable at a glance:** No Play/Next animation players. Every diagram communicates its whole story without clicking through frames.
- **Concrete example data everywhere:** Put real sample values (`order=#42`, `partition=3, offset=120`, `400 B`) directly on nodes, matrices, and sequence arrows.
- **Collapsible density:** Keep the active open decision, the active build step, and only the Happy Path plus newly added unreviewed scenarios expanded (`open`). Collapse settled decisions, completed build steps, agreed scenarios, and secondary failure cards so the page stays calm as the session grows.
- **Code blocks with offline syntax highlighting:** Always `<pre><code class="lang-<language>">...</code></pre>` (e.g. `lang-rust`, `lang-sql`, `lang-bash`, `lang-yaml`, `lang-json`, `lang-ts`, `lang-py`) with `<`, `>`, `&` escaped and newlines preserved. Never leave multi-line code snippets as plain monochrome text — highlight keywords, types, comments, strings, macros/attributes, and numbers offline via the starter template's inline tokenizer (zero CDNs or external libraries).

---

## Visual vocabulary (shapes and colors)

All inline SVG diagrams (C4 and Sequence) encode meaning along two orthogonal axes: **shape shows component kind**, and **color shows boundary ownership and change/flow state**. Keep the same element in the same shape across both C4 and Sequence diagrams.

### Shapes by kind

| Kind | Shape |
|---|---|
| Component or service | Rounded rectangle |
| Multi-instance unit (shards, pods, worker/thread pools, file sets) | Stacked rectangles: two offset copies behind the front box |
| Database, object store, or local disk / trace directory | Vertical cylinder |
| Queue or stream (Kafka topic, NATS subject) | Horizontal cylinder |
| Configuration, boundary, or env source | Boundary lollipop (vertical bar connected to a circle) |
| Person | Head and shoulders |
| External system | Its kind's shape with a dashed amber outline (`#e2a83c`, `5 3`) |

### Semantic state colors (C4 and Sequence)

| State | Border / Stroke | Box fill | Extra cue |
|---|---|---|---|
| Existing | `#d2d2d7` (C4) / `#86868b` (Sequence) | `#ffffff` | C4 grey left bar `#86868b` |
| Modified / active subject | `#93c5fd` (C4) / `#0071e3` (Sequence) | `#f5f9ff` | C4 blue left bar `#0071e3`; call arrow `#0071e3` |
| New / recovery handling | `#1b7f46` | `#f6fcf8` | C4 green left bar; new/handling arrow `#1b7f46`; sequence band `#eaf7ef` |
| Risk / bottleneck / diverging step | `#c53424` | `#fdf1ef` | C4 dashed risk arrow `#c53424`; sequence diverging band `#fdf1ef` |
| External | `#e2a83c` dashed `5 3` | `#fffaf0` | Amber text `#8f5400`; external lane uses `#fff6e5` so boxes stand out |
| Reply arrow (Sequence) | `#6e6e73` dashed `5 3` | — | Open arrowhead |
| Container/system boundary (C4) | `#a1a1aa` dashed `6 4` | `#fafafc` | Label in top-left corner |

### Paired group-lane palette (Sequence)

Every distinct container, process, storage zone, actor group, or external system sits in its own tinted lane. Adjacent internal lanes use different tints, and participant boxes stay white or a lighter tint so they stand out from their lane.

| Boundary role | Lane fill | Header ink | Lifeline stroke (dashed `5 4`) |
|---|---|---|---|
| Primary internal process / service | `#eef5ff` | `#005bb5` | `#c7c7cc` |
| Storage, local disk, or new subsystem | `#ecf8f0` | `#1b7f46` | `#a7e0be` |
| Tooling, analysis, or auxiliary boundary | `#f3efff` | `#6b46c1` | `#c4b5fd` |
| Human actor / initiator | `#f2f2f5` | `#424245` | `#c7c7cc` |
| External system or operating system | `#fff6e5` | `#8f5400` | `#e2a83c` |

### Shared drawing mechanics

- **Orthogonal arrows only:** draw horizontal and vertical segments with right-angle elbows; omit diagonal segments.
- **Flat modern styling:** soft fills, rounded corners, `1.4–1.7 px` strokes, template system font, zero gradients or drop shadows.
- **Color-matched unique markers:** give every `<marker>` an ID unique to its SVG (the workbench holds several SVGs on one page), and pair each arrow color and style (filled sync call, open async send, open dashed reply, green new/handling, red diverging) with a marker of the same stroke color.

---

## 1. Constraints, Consequence Chains & Why This Design

Avoid repeating constraints or decision lists across sections:

- **Section 2 (Existing System):** use `.constraint-grid` with `.constraint-card.is-constraint` (`<h4>Constraints</h4>`, fixed OS/runtime/protocol/codebase limits with concrete numbers) and `.constraint-card.is-choice` (`<h4>Open questions</h4>`, tagging unsettled items with `.badge.badge-proposed`).
- **Consequence chain visual:** whenever one root constraint drives multiple downstream requirements, render a compact horizontal chain (`root fact → effect → effect → design requirement`) as a small inline SVG or styled strip, replacing repeated causal prose across sections.
- **Section 4 (Target Design):** open with **Why this design** as a 3-column `.data-table` (`Simplest version | What breaks (verified) | What it requires`) linking each open trade-off directly to its Section 5 decision without duplicating Section 2's constraints or Section 5's queue.

---

## 2. C4 Diagrams (System Context, Container, Component)

Use in **Section 2 (Existing System)** and **Section 4 (Target Design)**. Follow [c4model.com](https://c4model.com/diagrams/notation) so every diagram stands on its own without prose. Draw each as a static inline SVG (`.diagram-svg` inside `.diagram-svg-wrap`, inside `.diagram-frame` with a `.diagram-caption`).

### Levels to draw

Zoom in one level at a time, so a reader sees where the change sits before seeing its parts:

1. **System Context (always):** the software system in scope as one box, the people who use it, and the external systems it depends on or serves.
2. **Container (always):** the system in scope opened up into its separately deployable or runnable units (services, workers, databases, buckets, queues), with the protocol on every arrow between them and to external systems.
3. **Component (when the change lives inside one container):** that container opened up into its components (code modules behind an interface).

Section 4 redraws the levels the change alters, marking new and modified elements; unchanged levels stay in Section 2.

### Rules

- **Title & legend:** the caption names the level and scope (`Container Diagram — historian-api`) and carries badges for every state, border and line style used (`Existing`, `Modified`, `New`, `External`, risk arrow).
- **Boundary:** one dashed boundary box around the system (Container level) or container (Component level) in scope, labelled with its name and type (`[Container: Snapshot Consumer · Rust]`). Callers sit on the left and external downstream systems on the right, outside the boundary.
- **Element anatomy:** every box shows its **name** (bold), **`[Type · Technology]`** (monospace), a 1–2 line **responsibility**, and an optional `Owns:` or `Risk:` line. Apply the shapes and semantic state colors from [Visual vocabulary](#visual-vocabulary-shapes-and-colors).
- **Relationships, drawn directly between boxes (never as a separate edge list):**
  - Unidirectional orthogonal arrows only (horizontal/vertical segments with right-angle elbows; draw two arrows for two-way communication).
  - The label is the specific operation in the arrow's direction, never a vague `"Uses"` or `"Calls"`, on a white-backed box.
  - Arrows between containers or systems carry the protocol (`[gRPC]`, `[HTTPS / S3 API]`, `[Kafka]`).
  - Default arrows use a filled `#4b5563` arrowhead; risky or unguarded paths use the `Risk` dashed arrow style with matching tinted label backing. Long spans run along the top or bottom margin so arrows stay clear of other boxes.

---

## 3. Sequence Diagram (UML Lifelines vs. Flow Table)

Use in **Section 2 (Current flow)**, **Section 3 (every scenario: the happy path and each failure or edge case, see § 4)** and **Section 4 (Target happy + failure recovery)**.

- **Multi-actor flow with replies, self-calls, retries, or failure branches (3+ participants):** a static inline SVG UML sequence diagram (`.diagram-svg` inside `.diagram-svg-wrap`, inside `.diagram-frame` with a `.diagram-caption`).
- **Linear transformation pipeline (few replies or branches):** a 4-column `.data-table` flow table: `# | Where | What happens | Result (sample)`.
- Never floating actor pills above a flat list of right-pointing arrows.

### Ordered diagram recipe

Build every sequence SVG from these layers in order, using the shapes, state colors, paired lane palette, and marker rules in [Visual vocabulary](#visual-vocabulary-shapes-and-colors):

1. **Caption and legend:** one-sentence scenario title plus badges for every semantic color used (`Current Flow`, `New`, `Existing`, `Diverges`, `Handling`, `Unexplained time`).
2. **Paired tinted group lanes:** one rounded lane behind the lifelines of each distinct container, process, storage zone, actor group, or external system, with its name in the matching header ink at the top (`historian-api process`, `Local disk`, `Analysis`, `External`). Lanes replace a separate boundary box.
3. **Participants (top, repeated at bottom on tall diagrams):** `3–8` participants across `2–4` lanes, ordered left to right by first involvement (initiator left, external systems right). Each participant uses the shape for its kind, carries its semantic state color (`Existing`, `Modified`, `New`, `Risk`, `External`), and shows its **name** (12–13 px semibold) plus an optional monospace **role/entrypoint subtitle** (9.5–10 px, e.g. `#[dial9::main]`, `workers · blocking`). Names and shapes match the C4 diagrams.
4. **Lifelines and activation bars:** one dashed vertical lifeline per participant in its lane's lifeline stroke, spaced evenly to fit the viewBox without label overlap (typically `120–180 px` for `4–8` participants). Add narrow activation bars only when who waits on whom is the point.
5. **Steps, phases, and branches (one step every `40–60 px`):**
   - Plain bold monospace step numbers (`01`, `02`, …) in the left margin.
   - Horizontal or downward messages only (never upward): solid + filled arrowhead for synchronous calls, solid + color-matched open arrowhead for asynchronous sends (queue, event, spawned task), dashed + open arrowhead for replies, right-hand U-loop for self-calls.
   - **Descriptive step labels with context (zero bare lines):** every arrow carries two lines that explain *what happens* and *with what context*:
     - **Action label (`11–12 px`, above the arrow):** a clear verb phrase naming what the step does — including execution mode, cadence, or caller context when relevant (e.g. `Load Config`, `Gather Metrics (async)`, `Publish Event`, `Save Metrics`, `read Parquet row groups (httpfs)`, `encode_history(batch), polled by tonic`, `seal segment (every 60 s)`). Avoid bare protocol names (`HTTP`, `gRPC`), generic labels (`call`, `send`), or unlabeled arrows.
     - **Context / sample payload (`10–10.5 px` monospace, below the arrow):** concrete sample data, timing, cadence, or runtime context (`MEAN · 1 d · 1 y`, `spawn_blocking`, `~50 ns each`, `DiskBuffer /tmp/dial9/{boot_id} · 1 GiB`).
     - Place a white backing rect behind **every** label or context line that crosses a lifeline. Draw a reply only when its value decides the next step; otherwise put the return on the call (`put_object(key): 200`).
   - **Phase dividers:** full-width line with a centred label pill (`Serve and record`, `Analyse`) when a scenario moves into a new phase.
   - **Branches and repetition:** `alt` (guards in `[ ]`, operands split by dashed lines), `opt`, or `loop [attempt < 3]` frames nested at most one level; deeper logic gets its own diagram.
   - **Failures, recovery, and invariants:** `Risk` band and arrow for a diverging step; lost message (filled dot at arrow end, no receiving lifeline) when a reply never arrives; `New / recovery handling` band and arrows for handling; state invariants in curly braces beside the lifeline (`{committed offset ≤ last offset in S3}`).

One scenario per diagram: the happy path gets one diagram, and failure cases follow the coverage rule in § 4.

Sources: Scott Ambler, [UML Sequence Diagrams: Diagramming Guidelines](https://agilemodeling.com/style/sequencediagram.htm) (ordering, labels, return values); [UML sequence diagram notation reference](https://www.uml-diagrams.org/sequence-diagrams-reference.html) (arrowheads, lost messages, state invariants, combined fragments); C4 model, [dynamic diagram](https://c4model.com/diagrams/dynamic) (a sequence-style view reuses the static diagram's elements).

---

## 4. Scenario Cards: Happy Path, Domain Grouping & Failure Cases

Section 3 models behaviour with EventStorming (`ddd-event-modeling.md`) and draws every scenario as a sequence diagram (§ 3).

### Scenario coverage: overview first, details on click

Cover every main state and outcome the derivation finds, without one diagram per state:

- **Coverage table at the TOP of Section 3** (`.data-table`): place the map of all main states and outcomes *above* the scenario cards, with each row linking directly to its card (`href="#scenario-..."`) and showing the diagram, step/operand, and status badge. A row without a diagram belongs in the Explicitly Not Handled callout or is marked open.
- **Happy path:** one sequence diagram (expanded `open` by default).
- **Failures that diverge at the same step:** one shared diagram, one `alt` operand per case with its guard (`[200 OK]`, `[no reply in 5 s]`, `[403 Forbidden]`).
- **A failure whose handling takes a different path:** its own card and diagram (for example, *partition revoked between the S3 write and the offset commit* skips the commit, which no other case does).
- **Default collapse rule:** keep the Happy Path and any newly added unreviewed scenario card `open`; collapse agreed cards and secondary failure cards so readers scan the top coverage table and open the diagrams they want to inspect.

### Scenario card contract

The template's script filters and counts scenario cards by these attributes, so every scenario card follows them:

- A collapsible `details.item-card` with a stable `id` (`#scenario-<slug>`) and `data-scenario-tags` holding the kind (`happy` or `failure`) and the status (`proposed` or `agreed`); the scenario count and filter bar read these tags.
- The summary shows a kind badge (`badge-agreed` "Happy Path" or `badge-failure` "Failure"), the scenario title, and a status badge (`badge-proposed` until agreed).
- The body holds the sequence diagram, then one `.gwt` Given/When/Then block per case (`.gwt-k` labels, `.gwt-v` values) with the diagram's sample values; each becomes a Pass 2 test.

### Domain grouping

Draw Domain Grouping as a small inline SVG showing each business-purpose area, the data it owns, and the cross-area arrow count (flagging high coupling for discussion). Skip a separate Domain Grouping card when the Component C4 SVG already depicts those exact boundaries and arrows.

### Explicitly Not Handled and Light Mode

- **Explicitly Not Handled:** a `.callout.is-warn` listing each case considered and left out, with the reason (*committing the same offset twice: Kafka commits are idempotent*).
- **Light Mode** (pure, stateless tasks): replace the diagrams with a `.data-table` of `Case | Input | Expected output | Why this case | Status`, one row per case with toy values.

---

## 5. Public Contract & End Picture

Use in **Section 4** to close Pass 1 before any implementation starts:

### Public contract black-box table

Place right before language signatures so caller-visible behavior stays clear without reading types. Render a `.data-table` with four columns:

`Operation | In (with sample) | Out (success) | Caller-Visible Failures`

Put concrete sample inputs (`key="p3/000120.parquet"`, `bytes (4.2 MiB)`), the success type/value, and only the agreed caller-visible error variants with short conditions.

### End Picture: what you get when done (visual + context)

Close Section 4 with a high-level visual summary of the finished experience from the user's or operator's point of view so there is zero ambiguity about what actually exists once the build finishes (for example, an interactive UI/viewer vs. raw files on disk vs. metrics/logs vs. an API endpoint):

1. **End-to-End Outcome SVG:** one compact inline SVG (reusing [Visual vocabulary](#visual-vocabulary-shapes-and-colors)) arranged left to right in three stages — **Trigger / Input** (how a user, caller, or operator enables or runs it) → **System in action** (summarized view of the new capability inside the system) → **Tangible outputs & consumption** (every concrete artifact produced and how a human or downstream service inspects or uses it, with brief context on each arrow).
2. **What You Get table (`.data-table`):** `Output / Artifact | Concrete sample & how you inspect it | Now vs. Later` — explicitly separating what is usable at the end of this slice from deferred items.
3. **One concrete output preview:** a real sample of the finished user-facing result (a sample command + output, API payload, structured log/metric line, or simple visual UI wireframe) paired with 1–2 lines of context on how to run or open it.

---

## 6. Visual-First Decision Card (Open & Settled)

Place a compact **Decision Queue** table at the top of Section 5 when multiple decisions are lined up (`# | Decision | Status`) so decisions stay in one home instead of scattering across earlier sections. The decision counter reads `#decisions details.item-card` and checks `.is-settled`, so follow this DOM contract:

- **Open state:** `details.item-card.is-open-decision` with `open` and a stable `id` (`#decision-<slug>`).
  - `<summary>` holds `.item-title-group` (`.badge.badge-active` "Open Decision" + `.item-title`) and `.item-summary-note` (recommended option).
  - `.item-body` leads visually in this order (avoid walls of prose):
    1. **Recommendation callout first** (`.callout` + `.callout-label` "Recommendation"): 1–2 sentences naming the winning option and the single deciding factor.
    2. **Constraint & toy example:** 2–3 tight sentences (or a compact consequence chain) plus concrete sample inputs/outputs (a small 2-row comparison table when outputs differ).
    3. **Visual ownership/flow comparison:** a compact side-by-side inline SVG showing how component boundaries, ownership, or execution threads differ between Option A and Option B (use `.option-flow` chips only for trivial linear calls).
    4. **Compact Trade-off Matrix** (`.data-table`): one row per criterion (`What changes`, `Code owned`, key domain dimensions, **`Worse when`**, `Change later`) with crisp 3–8 word cells and color badges across columns (`Option A (Recommended) | Option B | …`) — replacing long side-by-side bullet essays.
    5. **Collapsed Skeptic audit footer:** a closed nested `<details>` (*"Skeptic rules checked · N rules"*) listing the loaded `skeptic-*` stages and which each option meets or breaks, keeping citations auditable without interrupting the reader ahead of the options.
- **Settled state (after user decides):** swap `is-open-decision` → `is-settled`, remove `open`, change the summary badge to `.badge-agreed` ("Settled"), summarize the choice and one-line reason in `<summary>`, and mark the winning option column/card with `.is-chosen`.

---

## 7. Live Build Tracker (Chunk Plan, Pre-Code Preview & Step Cards)

The progress bar and sidebar step count read `#build-tracker details.item-card` and `data-step-status="done"` (or `.badge-done`). Structure `<!-- SLOT:BUILD_TRACKER -->` in three beats:

- **Step 0 — Chunk Plan table (before writing any code):** a `.data-table` with columns `Step | Mechanism / scenario | Files | Non-obvious internals | Commit boundary`. Size each chunk to one cohesive behavior or mechanism (`~40–60` lines), never cramming an entire crate or struct into one step. Wait for user approval on the plan before coding Step 1.
- **Pre-Code Mechanism Preview (non-trivial chunks):** before writing code for a chunk with threads, channels, panic/unwind guards, timeout bridges, state machines, or degraded fallbacks, add a compact **Mechanism Sketch** (inline SVG or short flow inside the active Step card showing threads, ownership, timeouts, and failure branches) plus any internal choice to approve, and wait for `"Go"`. Trivial wiring chunks skip this beat.
- **Active / Implemented Step card:** `details.item-card` with `id="step-<n>"`, `data-step-status="active"`, and `open`.
  - `<summary>` holds `.item-title-group` (`.badge.badge-active` "Step N · In Progress" + `.item-title`) and `.item-summary-note` (file path + test count).
  - `.item-body` opens with a `.where-strip` locator (`.where-label` "Where we are", `.where-node` items with `.is-current` on the active piece, separated by `.where-arrow`), an inline SVG **component diagram** (for ownership/boundaries) or **sequence diagram** (for threads, calls, timeouts, and branches) showing how the chunk works with invariants on the diagram (`{...}`) — no prose *"How it works"* bullet walls — paired with the focused syntax-highlighted `<pre><code class="lang-...">` excerpt, exact `skeptic-*` reference files read from disk, tests mapped to agreed scenarios, **Branches without a matching scenario**, **Small choices made without asking**, and actual **Checks** output (`fmt`, `clippy`, `test`).
- **Completed step:** switch `data-step-status="active"` → `"done"`, remove `open`, and swap the summary badge to `.badge-done`.

---

## 8. Verification (Scenario Coverage Matrix & Skeptic Review)

Use in **Section 7** once all build steps finish:

- **Scenario Coverage Matrix:** `<h3>` + `.data-table` with columns `Agreed Scenario (Section 3) | Implementation | Test | Status` (using `.badge.badge-done` "Covered" for covered rows and flagging any gap).
- **Closing Skeptic Review:** `<h3>` + `.callout.is-good` (with `.callout-label` "Skeptic Pass Complete") summarizing findings across all stages and noting any gap in `writing-with-skeptic.md` or a skeptic stage.

---

## Validation checklist

- [ ] Every `<!-- SLOT:... -->` marker is still intact for future updates.
- [ ] Hero status line, sidebar counts, and **Needs Your Input** strip match every open `Assumed` item and open decision; unpopulated Pass 2 sections are omitted from the rendered body during Pass 1.
- [ ] Earlier sections are updated in place when new evidence contradicts them (zero *"Correction to Section X"* patch callouts; zero duplicated constraint or decision lists across sections).
- [ ] Every `<pre><code>` carries a `lang-<language>` class for offline syntax highlighting, escapes `<`, `>`, `&`, and keeps newlines.
- [ ] No external URLs, CDNs, Mermaid, or ASCII main diagrams.
- [ ] Every inferred item is visibly badged `Assumed`.
- [ ] Section 2 has System Context and Container C4 diagrams (plus Component for the touched container), and Section 4 redraws altered levels. Every C4 diagram follows § 2: caption with level/scope and legend, dashed boundary, element name + `[Type · Tech]` + responsibility, unidirectional orthogonal arrows (no diagonals) with intent and inter-container protocol.
- [ ] Every C4 and Sequence diagram follows [Visual vocabulary](#visual-vocabulary-shapes-and-colors): shape encodes component kind consistently across diagrams, semantic state colors mark `Existing`/`Modified`/`New`/`Risk`/`External`, and `<marker>` IDs are unique per SVG with stroke-matched arrowheads (including open async markers).
- [ ] Section 3 opens with the Scenario Coverage Table linking to every card below; only the Happy Path and newly added unreviewed cards start `open`. Every Sequence diagram follows the § 3 recipe: distinct paired group lanes with contrasting participant boxes, lane-matched lifelines, plain monospace step numbers, descriptive verb-phrase step labels with concrete context/payloads (zero bare arrows or bare protocol names), white backing behind every label crossing a lifeline, phase dividers on multi-phase flows, and red/green bands on diverging/handling steps (or a 4-column flow table for linear pipelines).
- [ ] Section 4 closes Pass 1 with an **End Picture** (End-to-End Outcome SVG with context, `Now vs. Later` deliverables table, and one concrete output preview) so what the user gets when done is unambiguous.
- [ ] Every Section 5 Decision Card leads with the Recommendation, includes a visual ownership/flow comparison and compact Trade-off Matrix (with `Worse when` and `Change later`), and keeps `Skeptic rules checked` in a collapsed footer.
- [ ] In Pass 2, Section 6 opens with an approved Chunk Plan (`~40–60` lines per chunk, one mechanism/scenario each), non-trivial chunks show a Pre-Code Mechanism Sketch before coding, and every finished chunk updates its HTML Step card with the exact `skeptic-*` reference files read from disk.
- [ ] Prose follows `references/first-principles-and-prose.md` (literal technical prose).
