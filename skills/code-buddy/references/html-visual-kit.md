# HTML Visual Kit (Code Buddy Workbench)

## Contents

- [Design rules](#design-rules)
- [1. Physical & Runtime Constraints / Forced vs Chosen](#1-physical--runtime-constraints--forced-vs-chosen)
- [2. C4 Diagrams (System Context, Container, Component)](#2-c4-diagrams-system-context-container-component)
- [3. Sequence Diagram (UML Lifelines vs. Flow Table)](#3-sequence-diagram-uml-lifelines-vs-flow-table)
- [4. Scenario Cards: Happy Path, Domain Grouping & Failure Cases](#4-scenario-cards-happy-path-domain-grouping--failure-cases)
- [5. Public Contract Black-Box Table](#5-public-contract-black-box-table)
- [6. Collapsible Decision Card (Open & Settled)](#6-collapsible-decision-card-open--settled)
- [7. Live Build Tracker Step Card](#7-live-build-tracker-step-card)
- [8. Verification (Scenario Coverage Matrix & Skeptic Review)](#8-verification-scenario-coverage-matrix--skeptic-review)
- [Validation checklist](#validation-checklist)

Sections 1 and 5–8 give copy-paste HTML patterns for the `<!-- SLOT:... -->` markers of `templates/workbench-starter.html`; sections 2–4 give the rules for drawing C4 diagrams, sequence diagrams and scenario cards.
Every CSS class below is already defined in the starter template — avoid ad-hoc inline styles when a class
exists, and never pull external fonts, scripts, or Mermaid.

---

## Design rules

- **Apple-clean readability:** `17px` system font, `1.6` line height, `68ch` prose measure, generous whitespace,
  crisp neutral cards.
- **Static and readable at a glance:** No Play/Next animation players. Every diagram communicates its whole story
  without clicking through frames.
- **Concrete example data everywhere:** Put real sample values (`order=#42`, `partition=3, offset=120`, `400 B`)
  directly on nodes and sequence arrows.
- **Collapsible density:** Keep open decisions and the active build step expanded (`open`). Collapse settled
  decisions, completed build steps, and agreed scenarios so the page stays calm as the session grows.
- **Code blocks:** Always `<pre><code>...</code></pre>` with `<`, `>`, `&` escaped. Preserve newlines.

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
- **Element anatomy:** every box shows its **name** (bold), **`[Type · Technology]`** (monospace), a 1–2 line **responsibility**, and an optional `Owns:` or `Risk:` line. People, databases, queues and multi-instance elements use the shapes from the § 3 shapes table.
- **Relationships, drawn directly between boxes (never as a separate edge list):**
  - Unidirectional arrows only; draw two arrows for two-way communication.
  - The label is the specific operation in the arrow's direction, never a vague `"Uses"` or `"Calls"`.
  - Arrows between containers or systems carry the protocol (`[gRPC]`, `[HTTPS / S3 API]`, `[Kafka]`).
  - A risky or unguarded path is a red dashed arrow. Long spans run along the top or bottom margin so arrows stay clear of other boxes.

### Element states

| State | Border | Fill | Marker |
|---|---|---|---|
| Existing | `#d2d2d7` | `#ffffff` | grey left bar `#86868b` |
| Modified | `#93c5fd` | `#f5f9ff` | blue left bar `#0071e3` |
| New | `#1b7f46` | `#f6fcf8` | green left bar |
| External | `#e2a83c` dashed | `#fffaf0` | — |
| Boundary | `#a1a1aa` dashed `6 4` | `#fafafc` | label in the top-left corner |
| Risk arrow | `#c53424` dashed | label backing `#fdf1ef` | — |

Arrows use a filled arrowhead in `#4b5563` with a white-backed label box; marker ids stay unique per diagram, as in § 3.

---

## 3. Sequence Diagram (UML Lifelines vs. Flow Table)

Use in **Section 2 (Current flow)**, **Section 3 (every scenario: the happy path and each failure or edge case, see § 4)** and **Section 4 (Target happy + failure recovery)**.

- **Multi-actor flow with replies, self-calls, retries, or failure branches (3+ participants):** a static inline SVG UML sequence diagram (`.diagram-svg` inside `.diagram-svg-wrap`, inside `.diagram-frame` with a `.diagram-caption`).
- **Linear transformation pipeline (few replies or branches):** a 4-column `.data-table` flow table: `# | Where | What happens | Result (sample)`.
- Never floating actor pills above a flat list of right-pointing arrows.

### Rules

- **One scenario per diagram.** The happy path is one diagram; failure cases follow the coverage rule in § 4.
- **Lifelines:** one participant per lifeline, its shape at the top (repeated at the bottom on tall diagrams) and a dashed vertical line below; 3–7 participants. Order them left to right by first involvement: the initiator on the left, the external systems the flow calls on the right. Names match the C4 diagram's elements.
- **Messages run horizontal or downward, never upward.** Synchronous call: solid line, filled arrowhead. Asynchronous send (queue, event, spawned task): solid line, open arrowhead. Reply: dashed line, open arrowhead. Self-call: a right-hand U-loop back to the same lifeline.
- **Labels:** the operation with its arguments next to the arrowhead (`upload_snapshot(key)`), and a monospace sample payload below the arrow (`p=3, offset=120`) on a white backing so lifelines stay behind the text. Draw a reply only when its value decides the next step; otherwise put it on the call (`put_object(key): 200`).
- **Branches and repetition:** a frame with its operator in a tab at the top-left: `alt` (guards in `[ ]`, operands split by dashed lines), `opt`, or `loop [attempt < 3]`, nested at most one level; deeper logic gets its own diagram.
- **Failures and recovery:** a red band behind the step that diverges, with a red arrow; a lost message (filled dot at the arrow end, no receiving lifeline) for a reply that never arrives; a green band and green arrows for the handling.
- **Invariants:** a state invariant in curly braces beside the lifeline that must hold it, at the point where it must hold (`{committed offset ≤ last offset in S3}`).
- **Numbering and caption:** left-margin step numbers (`01`, `02`, …) in small circles; the caption names the scenario in one sentence and lists the badges used. Draw activation bars only when who waits on whom is the point.

### Participant shapes, group lanes and phase dividers

A participant's shape shows what kind of thing it is; a tinted lane shows which container or system owns it.

| Participant | Shape |
|---|---|
| Component or service | Rounded rectangle |
| Several instances of one thing (shards, pods, files) | Stacked rectangles: two offset copies behind the front one |
| Database or object store (PostgreSQL, S3) | Vertical cylinder |
| Queue or stream (Kafka topic, NATS subject) | Horizontal cylinder |
| Person | Head and shoulders |
| External system | Its shape with a dashed amber outline |

- **Group lane:** a tinted rounded column behind the lifelines of one container or system, its name at the top (`historian-api`, `Transport`); one tint per lane, amber for external systems. Lanes replace a separate boundary box on sequence diagrams.
- **Activation bar:** a narrow rectangle on a lifeline while that participant runs or waits for a reply.
- **Phase divider:** a full-width line with a centred label pill where the scenario moves to its next phase (`Publish & store`).

### Drawing conventions

Soft fills, rounded corners, 1.4–1.7 px strokes, the template's system font, no gradients or shadows. Lifelines about 210 px apart, one step every 40–60 px, participant names 13 px semibold, labels 11.5–12 px, payloads 10.5 px monospace.

| Element | Stroke | Fill |
|---|---|---|
| Call / asynchronous send | `#0071e3` solid | — |
| Reply | `#6e6e73` dashed `5 3` | — |
| Internal participant | `#86868b` (`#0071e3` when it is the subject) | `#ffffff` / `#f5f9ff` |
| External participant and lane | `#e2a83c` dashed | `#fffaf0` |
| Diverging step | `#c53424` | band `#fdf1ef` |
| Handling step | `#1b7f46` | band `#eaf7ef` |
| Lifeline | `#c7c7cc` dashed `5 4` | — |
| Group lane tints | — | `#eef5ff`, `#ecf8f0`, `#f3efff` |

Give arrowhead markers ids unique to each diagram, because the workbench holds several SVGs on one page.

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
- [ ] Section 2 has a System Context and a Container diagram (plus a Component diagram for the container the change touches), and Section 4 redraws each level the change alters. Every C4 diagram follows `c4model.com`: title names diagram type and scope, legend explains colors/borders/lines, dashed boundary frames the container/system, every element lists name + `[Type · Tech]` + responsibility, and arrows are unidirectional with intent and inter-container protocol.
- [ ] Sequence diagrams use inline SVG with actor lifelines, directional arrows, self-call loops, and dashed returns (or a 4-column flow table for linear pipelines) — never floating pills above a flat row list.
- [ ] Prose uses standard technical terms (no folk paraphrases or vague qualities like "locked down"), active voice, operation verbs (no "travels" / "in flight" / person verbs), no "may", and no "for now".
