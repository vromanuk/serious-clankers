# HTML Visual Kit (Code Buddy Workbench)

## Contents

- [Design rules](#design-rules)
- [1. Physical & Runtime Constraints / Forced vs Chosen](#1-physical--runtime-constraints--forced-vs-chosen)
- [2. C4 Component Diagram (Existing / Target System Map)](#2-c4-component-diagram-existing--target-system-map)
- [3. Rich Sequence Diagram (Happy & Failure Flows)](#3-rich-sequence-diagram-happy--failure-flows)
- [4. EventStorming Happy Path, Domain Grouping & Failure Cards](#4-eventstorming-happy-path-domain-grouping--failure-cards)
- [5. Public Contract Black-Box Table](#5-public-contract-black-box-table)
- [6. Collapsible Decision Card (Open & Settled)](#6-collapsible-decision-card-open--settled)
- [7. Live Build Tracker Step Card](#7-live-build-tracker-step-card)
- [8. Verification (Scenario Coverage Matrix & Skeptic Review)](#8-verification-scenario-coverage-matrix--skeptic-review)
- [Validation checklist](#validation-checklist)

Use these copy-paste HTML patterns inside the `<!-- SLOT:... -->` markers of `templates/workbench-starter.html`.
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

## 2. C4 Component Diagram (Existing / Target System Map)

Use in **Section 2 (Existing System)** and **Section 4 (Target Design)**. Mark each box with its change state:
`is-existing`, `is-modified`, `is-new`, or `is-external`.

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Component Map — Current System &amp; Proposed Touchpoints</span>
    <span>
      <span class="badge badge-muted">Existing</span>
      <span class="badge badge-active">Modified</span>
      <span class="badge badge-agreed">New</span>
      <span class="badge badge-proposed">External</span>
    </span>
  </div>

  <div class="c4-grid">
    <div class="c4-node is-existing">
      <div class="c4-node-head">
        <span class="c4-node-title">Kafka Consumer Loop</span>
        <span class="badge badge-muted">Existing</span>
      </div>
      <div class="c4-node-role">Polls telemetry batches and tracks per-partition windows.</div>
      <div class="c4-node-owns"><strong>Owns:</strong> partition state, offset commit cursor</div>
    </div>

    <div class="c4-node is-modified">
      <div class="c4-node-head">
        <span class="c4-node-title">Snapshot Uploader</span>
        <span class="badge badge-active">Modified</span>
      </div>
      <div class="c4-node-role">Uploads serialized snapshot files; gains bounded retry and per-attempt timeout.</div>
      <div class="c4-node-owns"><strong>Owns:</strong> S3 client wrapper, upload deadline</div>
    </div>

    <div class="c4-node is-external">
      <div class="c4-node-head">
        <span class="c4-node-title">S3 Object Store</span>
        <span class="badge badge-proposed">External</span>
      </div>
      <div class="c4-node-role">Stores Parquet snapshots; can time out, throttle (503), or drop replies.</div>
      <div class="c4-node-owns"><strong>Risk:</strong> partial outage stalls commits</div>
    </div>
  </div>

  <div class="c4-edges">
    <div class="c4-edge">
      <strong>Kafka Consumer Loop</strong>
      <span class="c4-edge-arrow">──►</span>
      <strong>Snapshot Uploader</strong>
      <span>sends <code>Snapshot { partition: 3, end_offset: 120, bytes: 4.2 MiB }</code></span>
    </div>
    <div class="c4-edge">
      <strong>Snapshot Uploader</strong>
      <span class="c4-edge-arrow">──►</span>
      <strong>S3 Object Store</strong>
      <span><code>PutObject(key="p3/000120.parquet")</code> (currently no timeout, no retry)</span>
    </div>
  </div>
</div>
```

---

## 3. Rich Sequence Diagram (Happy & Failure Flows)

Use in **Section 2 (Current flow)** and **Section 4 (Target happy + failure recovery)**. Add `is-failure` on the
step where things fail and `is-recovery` on the recovery step.

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Sequence — Snapshot Upload with S3 Timeout Recovery</span>
    <span class="badge badge-active">Target Flow</span>
  </div>

  <div class="seq-diagram">
    <div class="seq-actors">
      <span class="seq-actor-pill">Consumer Loop</span>
      <span class="seq-actor-pill">Snapshot Uploader</span>
      <span class="seq-actor-pill is-external">S3 Object Store</span>
      <span class="seq-actor-pill is-external">Kafka Broker</span>
    </div>

    <ol class="seq-steps">
      <li class="seq-step">
        <span class="seq-num">01</span>
        <span class="seq-from">Consumer Loop</span>
        <span class="seq-dir">──►</span>
        <span class="seq-to">Snapshot Uploader</span>
        <span class="seq-msg">upload snapshot <span class="seq-payload">p=3, offset=120</span></span>
      </li>
      <li class="seq-step is-failure">
        <span class="seq-num">02</span>
        <span class="seq-from">Snapshot Uploader</span>
        <span class="seq-dir">──✕</span>
        <span class="seq-to">S3 Object Store</span>
        <span class="seq-msg">attempt 1 timed out after 5s <span class="seq-payload">Timeout</span></span>
      </li>
      <li class="seq-step is-recovery">
        <span class="seq-num">03</span>
        <span class="seq-from">Snapshot Uploader</span>
        <span class="seq-dir">──►</span>
        <span class="seq-to">S3 Object Store</span>
        <span class="seq-msg">wait 180ms (full jitter), retry same key <span class="seq-payload">200 OK</span></span>
      </li>
      <li class="seq-step">
        <span class="seq-num">04</span>
        <span class="seq-from">Consumer Loop</span>
        <span class="seq-dir">──►</span>
        <span class="seq-to">Kafka Broker</span>
        <span class="seq-msg">commit offset after confirmed write <span class="seq-payload">p=3 → 120</span></span>
      </li>
    </ol>
  </div>
</div>
```

---

## 4. EventStorming Happy Path, Domain Grouping & Failure Cards

### Happy Path Lane (Section 3)

Wrap in `data-scenario-tags="happy proposed"` (flip to `agreed` once confirmed). Topbar `Scenarios` count updates
automatically from `[data-scenario-tags]`.

```html
<details class="item-card" data-scenario-tags="happy proposed" open>
  <summary>
    <div class="item-title-group">
      <span class="badge badge-agreed">Happy Path</span>
      <span class="item-title">Poll batch, upload snapshot, commit offsets</span>
    </div>
    <span class="badge badge-proposed">Needs Agreement</span>
  </summary>
  <div class="item-body">
    <div class="es-lane-wrap">
      <div class="es-lane">
        <div class="es-node es-actor">
          <span class="es-tag">Actor</span>
          <span class="es-name">Consumer Worker</span>
          <span class="es-sample">partition=3</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-event">
          <span class="es-tag">Event</span>
          <span class="es-name">WindowFilled</span>
          <span class="es-sample">offsets 1..120</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-cmd">
          <span class="es-tag">Command</span>
          <span class="es-name">WriteSnapshot</span>
          <span class="es-sample">p3/000120.parquet</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-ext">
          <span class="es-tag">External</span>
          <span class="es-name">S3 Store</span>
          <span class="es-sample">PutObject → 200</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-event">
          <span class="es-tag">Event</span>
          <span class="es-name">SnapshotWritten</span>
          <span class="es-sample">etag="a91f"</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-rule">
          <span class="es-tag">Rule</span>
          <span class="es-name">Whenever SnapshotWritten → CommitOffsets</span>
          <span class="es-sample">immediate, if owned</span>
        </div>
      </div>
    </div>
  </div>
</details>
```

### Domain Grouping & Cross-Boundary Coupling Check (Section 3)

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Domain Grouping — Cohesion &amp; Cross-Boundary Arrows</span>
    <span class="badge badge-agreed">Low Coupling · 2 Arrows</span>
  </div>
  <div class="c4-grid">
    <div class="c4-node is-existing">
      <div class="c4-node-head"><span class="c4-node-title">Windowing &amp; Offsets</span></div>
      <div class="c4-node-role">Accumulates partition records and commits offsets once durable.</div>
      <div class="c4-node-owns"><strong>Owns:</strong> partition windows, revocation state</div>
    </div>
    <div class="c4-node is-modified">
      <div class="c4-node-head"><span class="c4-node-title">Snapshot Durability</span></div>
      <div class="c4-node-role">Writes one snapshot idempotently under bounded retry and timeout.</div>
      <div class="c4-node-owns"><strong>Owns:</strong> retry schedule, S3 client calls</div>
    </div>
  </div>
  <div class="c4-edges">
    <div class="c4-edge"><strong>Windowing &amp; Offsets</strong><span class="c4-edge-arrow">──►</span><strong>Snapshot Durability</strong><span>1 call: <code>WriteSnapshot(key, bytes)</code></span></div>
    <div class="c4-edge"><strong>Snapshot Durability</strong><span class="c4-edge-arrow">──►</span><strong>Windowing &amp; Offsets</strong><span>1 outcome: <code>SnapshotWritten</code> or <code>UploadExhausted</code></span></div>
  </div>
</div>
```

### Failure / Edge-Case Scenario Card (Section 3)

Tag `data-scenario-tags="failure proposed"` before agreement, then flip to `data-scenario-tags="failure agreed"` and
remove `open` once agreed.

```html
<details class="item-card" id="scenario-partition-revoked" data-scenario-tags="failure proposed" open>
  <summary>
    <div class="item-title-group">
      <span class="badge badge-failure">Failure</span>
      <span class="item-title">Partition revoked between S3 write and offset commit</span>
    </div>
    <span class="badge badge-proposed">Proposed</span>
  </summary>
  <div class="item-body">
    <p><strong>Cause:</strong> A Kafka rebalance can happen in the gap between the S3 upload completing and the offset commit call.</p>

    <div class="es-lane-wrap">
      <div class="es-lane">
        <div class="es-node es-event">
          <span class="es-tag">Event</span>
          <span class="es-name">SnapshotWritten</span>
          <span class="es-sample">p=3, offset=120</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-risk">
          <span class="es-tag">Risk</span>
          <span class="es-name">PartitionRevoked</span>
          <span class="es-sample">rebalance took p=3</span>
        </div>
        <span class="es-arrow">→</span>
        <div class="es-node es-cmd">
          <span class="es-tag">Handling</span>
          <span class="es-name">SkipCommit</span>
          <span class="es-sample">new owner replays safely</span>
        </div>
      </div>
    </div>

    <div class="callout is-good">
      <div class="callout-label">Invariant Protected</div>
      Committed offset never exceeds the last offset durably written to S3; rewriting the same snapshot key is idempotent.
    </div>

    <div class="gwt">
      <span class="gwt-k">Given</span><span class="gwt-v"><code>SnapshotWritten(partition=3, offset=120)</code> and <code>PartitionRevoked(partition=3)</code></span>
      <span class="gwt-k">When</span><span class="gwt-v">the worker attempts <code>CommitOffsets(partition=3)</code></span>
      <span class="gwt-k">Then</span><span class="gwt-v">no commit is sent; partition 3 remains at its previous committed offset</span>
    </div>
  </div>
</details>
```

### Explicitly Not Handled Callout & Light Mode Table (Section 3)

```html
<div class="callout is-warn">
  <div class="callout-label">Explicitly Not Handled</div>
  Committing the same offset twice: Kafka offset commit is idempotent and requires no deduplication state.
</div>
```

For stateless/pure tasks (Light Mode), use a compact table instead of failure lanes:

```html
<table class="data-table">
  <thead>
    <tr><th>Case</th><th>Input</th><th>Expected Output</th><th>Why this case</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>First retry</td>
      <td><code>attempt=1, base=100ms, cap=5s, rand=0.5</code></td>
      <td><code>50ms</code></td>
      <td>Full jitter halves the base ceiling on attempt 1</td>
      <td><span class="badge badge-proposed">Proposed</span></td>
    </tr>
  </tbody>
</table>
```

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
      <li><code>shift</code> is clamped at <code>31</code> so <code>1u32 &lt;&lt; shift</code> never panics on overflow; <code>saturating_mul</code> handles large base durations cleanly.</li>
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
