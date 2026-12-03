# HTML Visual Kit (Code Buddy Workbench)

Use these copy-paste HTML patterns inside the `<!-- SLOT:... -->` markers of `templates/workbench-starter.html`.
Every CSS class below is already defined in the starter template — do not invent ad-hoc inline styles when a class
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
  decisions, completed build steps, and secondary scenarios so the page stays calm as the session grows.
- **Code blocks:** Always `<pre><code>...</code></pre>` with `<`, `>`, `&` escaped. Preserve newlines.

---

## 1. C4 Component Diagram (Existing / Target System Map)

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
      <div class="c4-node-role">Uploads serialized snapshot files; will gain bounded retry + timeout.</div>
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

## 2. Rich Sequence Diagram (Happy & Failure Flows)

Use in **Section 2 (Current flow)** and **Section 4 (Target happy + failure recovery)**. Add `is-failure` on the
step where things go wrong and `is-recovery` on the recovery step.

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

## 3. EventStorming Happy Path Lane (Section 3)

Wrap in `data-scenario-tags="happy agreed"` (or `proposed` before agreement) so the filter bar works.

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

---

## 4. Failure / Edge-Case Scenario Card (Section 3)

Tag `data-scenario-tags="failure proposed"` before agreement, then flip to `data-scenario-tags="failure agreed"` and
remove `open` once agreed (or keep `open` if currently under discussion).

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

---

## 5. Collapsible Decision Card (Section 5)

**While open (waiting for the user):** add `is-open-decision` and `open`.
**Once decided:** switch to `is-settled`, remove `open`, put the chosen option + 1-line reason in `<summary>`, and
mark the chosen `.option-card` with `is-chosen`.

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
    <p><strong>First principles:</strong> librdkafka holds every unacknowledged record in memory. Without a byte limit, a slow broker causes unbounded memory growth and an OOM kill.</p>
    <p><strong>Toy example:</strong> Limit <code>1,000 B</code>. Sends of <code>400 B</code> and <code>400 B</code> proceed (<code>800 B</code> used); a third <code>400 B</code> send waits until one delivery callback frees <code>400 B</code>.</p>
    <p><strong>Skeptic rules applied:</strong> <code>skeptic-async</code> (cancel safety of waiting tasks), <code>skeptic-reliability</code> (bounded memory), <code>skeptic-complexity</code> (avoid re-implementing fair waiting).</p>

    <div class="option-grid">
      <div class="option-card is-recommended">
        <div class="option-head">
          <span class="option-title">A. tokio::sync::Semaphore (bytes as permits)</span>
          <span class="badge badge-active">Recommended</span>
        </div>
        <div class="option-meta">
          <p><code>acquire_many(bytes)</code> waits fairly; poll thread calls <code>add_permits(bytes)</code> on ack.</p>
          <ul>
            <li><strong>Pros:</strong> Fair FIFO queueing and cancel safety built in; poll thread never blocks.</li>
            <li><strong>Cons:</strong> Permit count is <code>u32</code> (caps a single reservation at 4 GiB).</li>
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
        <div class="option-meta">
          <p>Waiter locks counter, checks space, awaits <code>Notify</code>; poll thread subtracts and notifies.</p>
          <ul>
            <li><strong>Pros:</strong> Supports <code>usize</code> byte counts above 4 GiB.</li>
            <li><strong>Cons:</strong> Re-implements fair waiting; cancelled futures can drop wake-ups unless handled carefully.</li>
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

---

## 6. Live Build Tracker Step Card (Section 6)

Update the progress bar (`width: N%`) and flip completed steps to collapsed `badge-done` rows. Keep the active step
expanded (`open`).

```html
<details class="item-card" id="step-1" open>
  <summary>
    <div class="item-title-group">
      <span class="badge badge-active">Step 1 · In Progress</span>
      <span class="item-title">Pure backoff delay calculator (<code>compute_backoff_delay</code>)</span>
    </div>
    <span class="item-summary-note">src/backoff.rs · 2 tests</span>
  </summary>
  <div class="item-body">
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
    <p><strong>How it works:</strong> Shifts are clamped at <code>31</code> and multiplied with <code>saturating_mul</code> so high attempt counts never overflow; passing <code>unit_random</code> in keeps the function deterministic in unit tests.</p>
    <p><strong>Small choices made without asking:</strong> Clamped <code>unit_random</code> to <code>0.0..=1.0</code> so caller rounding cannot panic <code>mul_f64</code>.</p>
    <p><strong>Checks:</strong> <code>cargo fmt --check</code> ok · <code>cargo clippy</code> ok · <code>cargo test</code> 2 passed.</p>
  </div>
</details>
```

---

## Validation checklist before telling the user to reload

- [ ] Every `<!-- SLOT:... -->` marker is still intact for future updates.
- [ ] Topbar stat pills (`Pass`, `Scenarios`, `Decisions`, `Steps`) and build progress bar match the page body.
- [ ] Every `<pre><code>` escapes `<`, `>`, `&` and keeps newlines.
- [ ] No external URLs, CDNs, Mermaid, or ASCII main diagrams.
- [ ] All newly added assumptions are visibly badged `Assumed`.
