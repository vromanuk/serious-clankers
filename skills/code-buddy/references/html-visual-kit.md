# HTML Visual Kit (Code Buddy Workbench)

## Contents

- [Design rules](#design-rules)
- [Visual vocabulary (shapes and colors)](#visual-vocabulary-shapes-and-colors)
- [1. Physical & Runtime Constraints / Forced vs Chosen](#1-physical--runtime-constraints--forced-vs-chosen)
- [2. C4 Diagrams (System Context, Container, Component)](#2-c4-diagrams-system-context-container-component)
- [3. Sequence Diagram (UML Lifelines vs. Flow Table)](#3-sequence-diagram-uml-lifelines-vs-flow-table)
- [4. Scenario Cards: Happy Path, Domain Grouping & Failure Cases](#4-scenario-cards-happy-path-domain-grouping--failure-cases)
- [5. Public Contract Black-Box Table](#5-public-contract-black-box-table)
- [6. Collapsible Decision Card (Open & Settled)](#6-collapsible-decision-card-open--settled)
- [7. Live Build Tracker Step Card](#7-live-build-tracker-step-card)
- [8. Verification (Scenario Coverage Matrix & Skeptic Review)](#8-verification-scenario-coverage-matrix--skeptic-review)
- [Validation checklist](#validation-checklist)

Sections 1 and 5–8 give copy-paste HTML patterns for the `<!-- SLOT:... -->` markers of `templates/workbench-starter.html`; the visual vocabulary and sections 2–4 give the rules for drawing C4 diagrams, sequence diagrams, and scenario cards.
Every CSS class below is already defined in the starter template — avoid ad-hoc inline styles when a class
exists, and never pull external fonts, scripts, or Mermaid.

---

## Design rules

- **Quiet Neutral Technical readability:** soft warm-neutral canvas (`#f7f6f3`), crisp white content surfaces (`#ffffff`), charcoal ink (`#1d1d1f` / `#424245`), quiet `1px` hairline borders, flat cards without heavy drop shadows, and a single calm accent (`#0066cc`).
- **Typography:** `17px` `SF Pro` system sans (`-apple-system`), `1.58` line height, `65ch` prose measure (diagrams, tables, and option grids expand wider), regular (`400`) body and semibold (`600`) headings without thin/ultralight weights, tabular numerals in tables, and `SF Mono` (`ui-monospace`) for code and payloads.
- **Color discipline:** reserve color for interactive focus, status badges, and semantic diagram lanes/states so diagrams stand out on a calm neutral stage.
- **Static and readable at a glance:** No Play/Next animation players. Every diagram communicates its whole story
  without clicking through frames.
- **Concrete example data everywhere:** Put real sample values (`order=#42`, `partition=3, offset=120`, `400 B`)
  directly on nodes and sequence arrows.
- **Collapsible density:** Keep open decisions and the active build step expanded (`open`). Collapse settled
  decisions, completed build steps, and agreed scenarios so the page stays calm as the session grows.
- **Code blocks:** Always `<pre><code>...</code></pre>` with `<`, `>`, `&` escaped. Preserve newlines.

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

## 1. Physical & Runtime Constraints / Forced vs Chosen

Use in **Section 2** (verified runtime/physical constraints) and **Section 4** (opening "Why this shape:
Naive → Real, Forced vs Chosen" before the Target C4 map and public signatures).

```html
<div class="constraint-grid">
  <div class="constraint-card is-forced">
    <h4>Forced by constraints</h4>
    <ul>
      <li><strong>No cross-system transaction:</strong> S3 <code>PutObject</code> and Kafka offset commit are two
        separate remote calls; a crash or rebalance between them requires idempotent S3 writes.</li>
      <li><strong>Pod memory ceiling (512 MiB):</strong> <code>librdkafka</code> queues unacknowledged records in
        memory, so sends must reserve bytes before enqueueing.</li>
    </ul>
  </div>

  <div class="constraint-card is-chosen">
    <h4>Chosen (open to trade-offs)</h4>
    <ul>
      <li><strong>Retry policy:</strong> Capped exponential backoff with full jitter up to a deadline, then pause
        the partition <span class="badge badge-proposed">Proposed</span>.</li>
      <li><strong>Uploader surface:</strong> One job struct <code>SnapshotUploader</code> owning the S3 client and
        retry policy.</li>
    </ul>
  </div>
</div>
```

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

### Scenario coverage: which diagrams to draw

Cover every main state and outcome the derivation finds, without one diagram per state:

- **Happy path:** one sequence diagram.
- **Failures that diverge at the same step:** one shared diagram, one `alt` operand per case with its guard (`[200 OK]`, `[no reply in 5 s]`, `[403 Forbidden]`).
- **A failure whose handling takes a different path:** its own card and diagram (for example, *partition revoked between the S3 write and the offset commit* skips the commit, which no other case does).
- **Coverage table** (`.data-table`): one row per main state or outcome, with the diagram and step or operand that covers it and its status badge. A row without a diagram belongs in the Explicitly Not Handled callout or is not covered yet.

### Scenario card contract

The template's script filters and counts scenario cards by these attributes, so every scenario card follows them:

- A collapsible `details.item-card` with `data-scenario-tags` holding the kind (`happy` or `failure`) and the status (`proposed` or `agreed`); the topbar `Scenarios` count and the filter bar read these tags.
- The summary shows a kind badge (`badge-agreed` "Happy Path" or `badge-failure` "Failure"), the scenario title, and a status badge (`badge-proposed` until agreed). A proposed card stays `open`; an agreed card loses `open`.
- The body holds the sequence diagram, then one `.gwt` Given/When/Then block per case (`.gwt-k` labels, `.gwt-v` values) with the diagram's sample values; each becomes a Pass 2 test.

### Domain grouping

A `.c4-grid` of `.c4-node` cards, one per business-purpose area, each with its one-line role and the data it owns, followed by `.c4-edges` listing every arrow that crosses between areas with its call or outcome. The caption badge states the arrow count, and many arrows between two areas flag the split for discussion.

### Explicitly Not Handled and Light Mode

- **Explicitly Not Handled:** a `.callout.is-warn` listing each case considered and left out, with the reason (*committing the same offset twice: Kafka commits are idempotent*).
- **Light Mode** (pure, stateless tasks): replace the diagrams with a `.data-table` of `Case | Input | Expected output | Why this case | Status`, one row per case with toy values.

---

## 5. Public Contract Black-Box Table

Use in **Section 4** right before language signatures so caller-visible behavior stays clear without reading types.

```html
<table class="data-table">
  <thead>
    <tr><th>Operation</th><th>In (with sample)</th><th>Out (success)</th><th>Caller-Visible Failures</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>upload_snapshot</code></td>
      <td><code>key="p3/000120.parquet"</code>, <code>bytes (4.2 MiB)</code></td>
      <td><code>SnapshotReceipt { etag }</code></td>
      <td><code>UploadError::Exhausted</code> (retried until deadline) · <code>UploadError::Rejected</code> (4xx, no retry)</td>
    </tr>
  </tbody>
</table>
```

---

## 6. Collapsible Decision Card (Open & Settled)

### Open state (waiting for user)

Add `is-open-decision` and `open`. Include `.option-flow` inside each option when options differ in ownership,
state, or execution thread, and always include **Worse when**.

```html
<details class="item-card is-open-decision" id="decision-buffer-wait" open>
  <summary>
    <div class="item-title-group">
      <span class="badge badge-active">Open Decision</span>
      <span class="item-title">How a send waits for buffer room</span>
    </div>
    <span class="item-summary-note">Recommended: Option A (tokio Semaphore)</span>
  </summary>
  <div class="item-body">
    <p><strong>First principles:</strong> <code>librdkafka</code> stores every unacknowledged record in process memory. Without a byte limit, a slow broker causes unbounded memory growth and an OOM kill, so sends must reserve bytes before enqueueing and release the wait cleanly if cancelled.</p>
    <p><strong>Toy example:</strong> Limit <code>1,000 B</code>. Sends of <code>400 B</code> and <code>400 B</code> proceed (<code>800 B</code> used); a third <code>400 B</code> send waits until one delivery callback frees <code>400 B</code>.</p>
    <p><strong>Skeptic rules applied:</strong> <code>skeptic-async</code> (cancel safety of waiting tasks), <code>skeptic-reliability</code> (bounded memory), <code>skeptic-complexity</code> (avoid re-implementing fair waiting).</p>

    <div class="option-grid">
      <div class="option-card is-recommended">
        <div class="option-head">
          <span class="option-title">A. tokio::sync::Semaphore (bytes as permits)</span>
          <span class="badge badge-active">Recommended</span>
        </div>
        <div class="option-flow">
          <span class="option-flow-box">send</span>
          <span class="option-flow-arrow">acquire_many(300) →</span>
          <span class="option-flow-box">Semaphore</span>
          <span class="option-flow-arrow">← add_permits(300)</span>
          <span class="option-flow-box">poll thread</span>
        </div>
        <div class="option-meta">
          <ul>
            <li><strong>Pros:</strong> Fair FIFO queueing and cancel safety built in; poll thread never blocks.</li>
            <li><strong>Cons:</strong> Permit count is <code>u32</code> (caps a single reservation at 4 GiB).</li>
            <li><strong>Worse when:</strong> A single send must reserve more than 4 GiB atomically.</li>
            <li><strong>Skeptic:</strong> Meets <code>skeptic-async</code> and <code>skeptic-complexity</code>.</li>
            <li><strong>Change later:</strong> Easy (private internal field).</li>
          </ul>
        </div>
      </div>

      <div class="option-card">
        <div class="option-head">
          <span class="option-title">B. Mutex&lt;usize&gt; + Notify</span>
          <span class="badge badge-muted">Alternative</span>
        </div>
        <div class="option-flow">
          <span class="option-flow-box">send</span>
          <span class="option-flow-arrow">lock → check → await Notify</span>
          <span class="option-flow-box">count</span>
          <span class="option-flow-arrow">← lock, sub, notify</span>
          <span class="option-flow-box">poll thread</span>
        </div>
        <div class="option-meta">
          <ul>
            <li><strong>Pros:</strong> Supports <code>usize</code> byte counts above 4 GiB.</li>
            <li><strong>Cons:</strong> Re-implements fair waiting; cancelled waiters can miss wake-ups without custom bookkeeping.</li>
            <li><strong>Worse when:</strong> Callers cancel sends via <code>select!</code> or request timeouts (risks permanent stall).</li>
            <li><strong>Skeptic:</strong> Higher cancel-safety risk under <code>skeptic-async</code>.</li>
            <li><strong>Change later:</strong> Easy (private internal field).</li>
          </ul>
        </div>
      </div>
    </div>

    <div class="callout">
      <div class="callout-label">Recommendation</div>
      Pick <strong>A</strong>: 4 GiB is orders of magnitude above any Kafka batch, and it avoids custom wake-up logic.
    </div>
  </div>
</details>
```

### Settled state (after user decides)

Switch `is-open-decision` → `is-settled`, remove `open`, update the summary badge to `badge-agreed`, summarize
the choice + 1-line reason in `<summary>`, and mark the winning `.option-card` with `is-chosen`. Topbar
`Decisions` count updates automatically.

```html
<details class="item-card is-settled" id="decision-buffer-wait">
  <summary>
    <div class="item-title-group">
      <span class="badge badge-agreed">Settled</span>
      <span class="item-title">Buffer backpressure → tokio Semaphore</span>
    </div>
    <span class="item-summary-note">Fair FIFO waiting &amp; cancel safety built in; 4 GiB cap far above batch size</span>
  </summary>
  <div class="item-body">
    <!-- Keep full option-grid intact with class="option-card is-chosen" on the winning option -->
  </div>
</details>
```

---

## 7. Live Build Tracker Step Card

Keep the active step `open` (`data-step-status="active"`). Flip completed steps to `data-step-status="done"`,
remove `open`, and change the badge to `badge-done` — the progress bar and topbar `Steps` pill update
automatically.

```html
<details class="item-card" id="step-1" data-step-status="active" open>
  <summary>
    <div class="item-title-group">
      <span class="badge badge-active">Step 1 · In Progress</span>
      <span class="item-title">Pure backoff delay calculator (<code>compute_backoff_delay</code>)</span>
    </div>
    <span class="item-summary-note">src/backoff.rs · 2 tests</span>
  </summary>
  <div class="item-body">
    <div class="where-strip">
      <span class="where-label">Where we are</span>
      <span class="where-node">Consumer Loop</span>
      <span class="where-arrow">→</span>
      <span class="where-node is-current">Backoff Policy (this step)</span>
      <span class="where-arrow">→</span>
      <span class="where-node">S3 Uploader</span>
      <span class="where-arrow">→</span>
      <span class="where-node">Offset Commit</span>
    </div>

    <p><strong>Skeptic stages loaded:</strong> <code>skeptic-testability</code> (pure decision, random fraction passed in), <code>skeptic-naming</code>, <code>skeptic-comments</code>, <code>skeptic-hard-rules</code>.</p>
    <p><strong>Tests from agreed scenarios:</strong></p>
    <ul>
      <li><code>delay_stays_within_exponential_cap</code> — covers <em>S3 write times out</em></li>
      <li><code>attempt_overflow_clamps_to_max_delay</code> — guards shift overflow on high attempt counts</li>
    </ul>
    <pre><code>pub fn compute_backoff_delay(attempt: u32, base: Duration, cap: Duration, unit_random: f64) -&gt; Duration {
    let shift = attempt.saturating_sub(1).min(31);
    let ceiling = base.saturating_mul(1u32 &lt;&lt; shift).min(cap);
    ceiling.mul_f64(unit_random.clamp(0.0, 1.0))
}</code></pre>
    <p><strong>How it works (key invariants):</strong></p>
    <ul>
      <li>Clamps <code>shift</code> at <code>31</code> so <code>1u32 &lt;&lt; shift</code> never panics on overflow; <code>saturating_mul</code> handles large base durations cleanly.</li>
      <li>Passing <code>unit_random</code> in as a parameter keeps RNG out of decision code so unit tests stay deterministic.</li>
    </ul>
    <p><strong>Branches without a matching scenario:</strong> None.</p>
    <p><strong>Small choices made without asking:</strong> Clamped <code>unit_random</code> to <code>0.0..=1.0</code> so caller rounding cannot panic <code>mul_f64</code>.</p>
    <p><strong>Checks:</strong> <code>cargo fmt --check</code> ok · <code>cargo clippy</code> ok · <code>cargo test</code> 2 passed.</p>
  </div>
</details>
```

---

## 8. Verification (Scenario Coverage Matrix & Skeptic Review)

Use in **Section 7** once all build steps finish.

```html
<h3>Scenario Coverage Matrix</h3>
<table class="data-table">
  <thead>
    <tr><th>Agreed Scenario (Section 3)</th><th>Implementation</th><th>Test</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Happy path: upload snapshot then commit</td>
      <td><code>src/uploader.rs:42</code></td>
      <td><code>upload_then_commit_updates_offset</code></td>
      <td><span class="badge badge-done">Covered</span></td>
    </tr>
    <tr>
      <td>Partition revoked between S3 write and commit</td>
      <td><code>src/consumer.rs:88</code></td>
      <td><code>skips_commit_after_partition_revoked</code></td>
      <td><span class="badge badge-done">Covered</span></td>
    </tr>
  </tbody>
</table>

<h3>Closing Skeptic Review</h3>
<div class="callout is-good">
  <div class="callout-label">Skeptic Pass Complete</div>
  All 10 stages + <code>## Async</code> checked. 0 blockers, 0 high, 1 low (tightened doc comment on <code>RetryPolicy</code>). No gaps found in <code>writing-with-skeptic.md</code>.
</div>
```

---

## Validation checklist

- [ ] Every `<!-- SLOT:... -->` marker is still intact for future updates.
- [ ] Topbar `Pass` pill (`#stat-pass`) and hero stepper match the current pass (Scenario, Decision, and Step counts plus the build progress bar auto-sync from DOM tags/classes on page load).
- [ ] Every `<pre><code>` escapes `<`, `>`, `&` and keeps newlines.
- [ ] No external URLs, CDNs, Mermaid, or ASCII main diagrams.
- [ ] Every inferred item is visibly badged `Assumed`.
- [ ] Section 2 has System Context and Container C4 diagrams (plus Component for the touched container), and Section 4 redraws altered levels. Every C4 diagram follows § 2: caption with level/scope and legend, dashed boundary, element name + `[Type · Tech]` + responsibility, unidirectional orthogonal arrows (no diagonals) with intent and inter-container protocol.
- [ ] Every C4 and Sequence diagram follows [Visual vocabulary](#visual-vocabulary-shapes-and-colors): shape encodes component kind consistently across diagrams, semantic state colors mark `Existing`/`Modified`/`New`/`Risk`/`External`, and `<marker>` IDs are unique per SVG with stroke-matched arrowheads (including open async markers).
- [ ] Every Sequence diagram follows the § 3 recipe: distinct paired group lanes with contrasting participant boxes, lane-matched lifelines, plain monospace step numbers, descriptive verb-phrase step labels with concrete context/payloads (zero bare arrows or bare protocol names), white backing behind every label crossing a lifeline, phase dividers on multi-phase flows, and red/green bands on diverging/handling steps (or a 4-column flow table for linear pipelines).
- [ ] Prose follows `references/first-principles-and-prose.md` (literal technical prose).
