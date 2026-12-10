# HTML Visual Kit (Code Buddy Workbench)

## Contents

- [Design rules](#design-rules)
- [1. Physical & Runtime Constraints / Forced vs Chosen](#1-physical--runtime-constraints--forced-vs-chosen)
- [2. C4 Container / Component Diagram (Existing / Target System Map)](#2-c4-container--component-diagram-existing--target-system-map)
- [3. Sequence Diagram (UML Lifelines vs. Flow Table)](#3-sequence-diagram-uml-lifelines-vs-flow-table)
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

## 2. C4 Container / Component Diagram (Existing / Target System Map)

Use in **Section 2 (Existing System)** and **Section 4 (Target Design)**. Follow [c4model.com](https://c4model.com/diagrams/notation) so every diagram stands on its own without prose:

- **Title & legend:** state diagram type and scope in `.diagram-caption` (`Component Diagram — Snapshot Consumer`), and pair it with a legend covering every state, border, and line style (`Existing`, `Modified`, `New`, `External`, risk arrow).
- **Clear abstraction boundary:** distinguish **Containers** (separately deployable services, workers, databases, buckets) from **Components** (code modules behind an interface inside one container). Enclose the scoped container or system in one **dashed boundary box** labeled with its name and type (`[Container: Snapshot Consumer · Rust]`). Place callers on the left and external downstream systems on the right, outside the boundary.
- **Element anatomy:** every box shows **Name** (bold), **`[Type · Technology/Crate]`** (monospace), a 1–2 line **responsibility**, and an optional `Owns:` or `Risk:` line.
- **Relationships (arrows directly between boxes — never a separate edge list underneath):**
  - **Unidirectional** arrows only (draw two separate arrows for two-way communication).
  - **Intent matching direction** — specific operation verb, never vague `"Uses"` or `"Calls"`.
  - **Protocol / technology on inter-container arrows** (`[gRPC]`, `[HTTPS / S3 API]`, `[Kafka]`).
  - Highlight risk or unguarded paths with a red dashed arrow; route long spans along the top or bottom margin so arrows stay clear of intermediate boxes.
- **Draw as static inline `<svg class="diagram-svg">`** inside `.diagram-svg-wrap` (zero JS, zero external dependencies).

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Component Diagram — Snapshot Consumer (Current)</span>
    <span>
      <span class="badge badge-muted">Existing</span>
      <span class="badge badge-active">Modified</span>
      <span class="badge badge-agreed">New</span>
      <span class="badge badge-proposed">External</span>
      <span class="badge badge-failure">Unguarded / Risk</span>
    </span>
  </div>

  <div class="diagram-svg-wrap">
    <svg class="diagram-svg" viewBox="0 0 920 260" width="920" height="260" role="img" aria-label="Component diagram of Snapshot Consumer showing Kafka Broker, Consumer Loop, Snapshot Uploader, and S3 Object Store">
      <defs>
        <marker id="c4-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#4b5563"/>
        </marker>
        <marker id="c4-arrow-risk" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#c53424"/>
        </marker>
        <marker id="c4-arrow-ret" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#6e6e73"/>
        </marker>
      </defs>

      <!-- Container boundary -->
      <rect x="214" y="14" width="492" height="196" rx="12" fill="#fafafc" stroke="#a1a1aa" stroke-width="1.5" stroke-dasharray="6 4"/>
      <text x="228" y="34" font-size="11.5" font-weight="600" fill="#6e6e73">Snapshot Consumer [Container · Rust]</text>

      <!-- Caller / External (left): Kafka Broker -->
      <rect x="12" y="54" width="166" height="114" rx="10" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="24" y="76" font-size="13.5" font-weight="700" fill="#1d1d1f">Kafka Broker</text>
      <text x="24" y="93" font-size="11" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#8f5400">[External · Stream]</text>
      <text x="24" y="114" font-size="11.5" fill="#424245">Delivers partition batches</text>
      <text x="24" y="130" font-size="11.5" fill="#424245">and stores committed</text>
      <text x="24" y="146" font-size="11.5" fill="#424245">offsets.</text>

      <!-- Component 1 (Existing): Consumer Loop -->
      <rect x="234" y="54" width="194" height="124" rx="10" fill="#ffffff" stroke="#d2d2d7" stroke-width="1.5"/>
      <rect x="234" y="54" width="4" height="124" rx="2" fill="#86868b"/>
      <text x="248" y="76" font-size="13.5" font-weight="700" fill="#1d1d1f">Consumer Loop</text>
      <text x="248" y="93" font-size="11" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#6e6e73">[Component · consumer.rs]</text>
      <text x="248" y="114" font-size="11.5" fill="#424245">Polls record batches and</text>
      <text x="248" y="130" font-size="11.5" fill="#424245">tracks partition windows.</text>
      <text x="248" y="156" font-size="11" fill="#6e6e73">Owns: offset commit cursor</text>

      <!-- Component 2 (Modified): Snapshot Uploader -->
      <rect x="492" y="54" width="194" height="124" rx="10" fill="#f5f9ff" stroke="#93c5fd" stroke-width="1.5"/>
      <rect x="492" y="54" width="4" height="124" rx="2" fill="#0071e3"/>
      <text x="506" y="76" font-size="13.5" font-weight="700" fill="#1d1d1f">Snapshot Uploader</text>
      <text x="506" y="93" font-size="11" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#005bb5">[Component · uploader.rs]</text>
      <text x="506" y="114" font-size="11.5" fill="#424245">Uploads Parquet snapshots;</text>
      <text x="506" y="130" font-size="11.5" fill="#424245">gains retry + timeout.</text>
      <text x="506" y="156" font-size="11" fill="#6e6e73">Owns: S3 client wrapper</text>

      <!-- External (right): S3 Object Store -->
      <rect x="742" y="54" width="166" height="114" rx="10" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="754" y="76" font-size="13.5" font-weight="700" fill="#1d1d1f">S3 Object Store</text>
      <text x="754" y="93" font-size="11" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#8f5400">[External · Storage]</text>
      <text x="754" y="114" font-size="11.5" fill="#424245">Stores Parquet snapshots;</text>
      <text x="754" y="130" font-size="11.5" fill="#424245">can throttle (503) or</text>
      <text x="754" y="146" font-size="11.5" fill="#424245">time out.</text>

      <!-- Relationship 1: Kafka -> Consumer Loop -->
      <line x1="178" y1="98" x2="232" y2="98" stroke="#4b5563" stroke-width="1.6" marker-end="url(#c4-arrow)"/>
      <rect x="176" y="64" width="58" height="26" rx="4" fill="#ffffff" stroke="#e5e5ea"/>
      <text x="205" y="76" text-anchor="middle" font-size="10.5" font-weight="600" fill="#1d1d1f">Polls</text>
      <text x="205" y="87" text-anchor="middle" font-size="9.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#6e6e73">[Kafka]</text>

      <!-- Relationship 2: Consumer Loop -> Snapshot Uploader -->
      <line x1="428" y1="112" x2="490" y2="112" stroke="#4b5563" stroke-width="1.6" marker-end="url(#c4-arrow)"/>
      <rect x="430" y="80" width="58" height="26" rx="4" fill="#ffffff" stroke="#e5e5ea"/>
      <text x="459" y="92" text-anchor="middle" font-size="10.5" font-weight="600" fill="#1d1d1f">Uploads</text>
      <text x="459" y="103" text-anchor="middle" font-size="9.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#6e6e73">4.2 MiB</text>

      <!-- Relationship 3 (Risk): Snapshot Uploader -> S3 -->
      <line x1="686" y1="112" x2="740" y2="112" stroke="#c53424" stroke-width="1.7" stroke-dasharray="5 3" marker-end="url(#c4-arrow-risk)"/>
      <rect x="681" y="70" width="66" height="34" rx="4" fill="#fdf1ef" stroke="#f5c6c0"/>
      <text x="714" y="83" text-anchor="middle" font-size="10.5" font-weight="600" fill="#c53424">PutObject</text>
      <text x="714" y="94" text-anchor="middle" font-size="9.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#c53424">[HTTPS]</text>
      <text x="714" y="103" text-anchor="middle" font-size="9" fill="#9a2418">no timeout</text>

      <!-- Relationship 4 (Return / bottom lane): Consumer Loop -> Kafka commit -->
      <path d="M 331 178 L 331 232 L 95 232 L 95 170" fill="none" stroke="#6e6e73" stroke-width="1.5" stroke-dasharray="5 3" marker-end="url(#c4-arrow-ret)"/>
      <rect x="136" y="219" width="154" height="24" rx="5" fill="#ffffff" stroke="#d2d2d7"/>
      <text x="213" y="235" text-anchor="middle" font-size="10.5" fill="#424245">Commits offset (p=3 → 120) [Kafka]</text>
    </svg>
  </div>
</div>
```

---

## 3. Sequence Diagram (UML Lifelines vs. Flow Table)

Use in **Section 2 (Current flow)** and **Section 4 (Target happy + failure recovery)**. Pick the shape that fits the flow:

- **Multi-actor flow with replies, self-calls, retries, or failure branches (3+ participants):** draw a **static inline `<svg>` UML sequence diagram** inside `.diagram-frame`:
  - **Actor boxes** across the top (repeated at the bottom on tall diagrams), dashed amber for external systems, solid for internal components.
  - **Vertical dashed lifelines** running down from every actor box.
  - **True directional horizontal arrows** between lifelines: solid for calls (left-to-right or right-to-left), dashed for returns/streams, right-hand U-loop back to the same lifeline for **self-calls**, red band + red arrow for **failure** steps, green band + green arrow for **recovery** steps.
  - **Left-margin step numbers** (`01`, `02`, …), concise action text above the arrow, and a monospace sample payload below it (white-backed so vertical lifelines stay behind text).
- **Linear transformation pipeline (few replies or branches):** use a compact 4-column **Flow Table** (`# | Where | What happens | Result (sample)`).
- Never emit floating actor pills above a flat list of right-pointing arrows.

### UML Sequence Diagram (`<svg>` reference example)

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Sequence Diagram — Snapshot Upload with S3 Timeout Recovery</span>
    <span>
      <span class="badge badge-active">Target Flow</span>
      <span class="badge badge-failure">Failure</span>
      <span class="badge badge-agreed">Recovery</span>
    </span>
  </div>

  <div class="diagram-svg-wrap">
    <svg class="diagram-svg" viewBox="0 0 860 390" width="860" height="390" role="img" aria-label="Sequence diagram showing Consumer Loop, Snapshot Uploader, S3 Object Store, and Kafka Broker handling an S3 timeout and retry">
      <defs>
        <marker id="seq-call" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#0071e3"/>
        </marker>
        <marker id="seq-ret" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#6e6e73"/>
        </marker>
        <marker id="seq-fail" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#c53424"/>
        </marker>
        <marker id="seq-ok" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
          <path d="M 0 1 L 10 5 L 0 9 z" fill="#1b7f46"/>
        </marker>
      </defs>

      <!-- Step bands (drawn behind lifelines) -->
      <rect x="10" y="132" width="840" height="54" rx="6" fill="#fdf1ef"/>
      <rect x="10" y="246" width="840" height="54" rx="6" fill="#eaf7ef"/>

      <!-- Lifelines (x = 135, 345, 555, 765) -->
      <line x1="135" y1="50" x2="135" y2="342" stroke="#c7c7cc" stroke-width="1.4" stroke-dasharray="5 4"/>
      <line x1="345" y1="50" x2="345" y2="342" stroke="#c7c7cc" stroke-width="1.4" stroke-dasharray="5 4"/>
      <line x1="555" y1="50" x2="555" y2="342" stroke="#e2a83c" stroke-width="1.4" stroke-dasharray="5 4"/>
      <line x1="765" y1="50" x2="765" y2="342" stroke="#e2a83c" stroke-width="1.4" stroke-dasharray="5 4"/>

      <!-- Top actor boxes -->
      <rect x="61" y="12" width="148" height="38" rx="8" fill="#ffffff" stroke="#86868b" stroke-width="1.4"/>
      <text x="135" y="35" text-anchor="middle" font-size="13" font-weight="600" fill="#1d1d1f">Consumer Loop</text>

      <rect x="267" y="12" width="156" height="38" rx="8" fill="#f5f9ff" stroke="#0071e3" stroke-width="1.4"/>
      <text x="345" y="35" text-anchor="middle" font-size="13" font-weight="600" fill="#1d1d1f">Snapshot Uploader</text>

      <rect x="481" y="12" width="148" height="38" rx="8" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.4" stroke-dasharray="5 3"/>
      <text x="555" y="35" text-anchor="middle" font-size="13" font-weight="600" fill="#8f5400">S3 Object Store</text>

      <rect x="691" y="12" width="148" height="38" rx="8" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.4" stroke-dasharray="5 3"/>
      <text x="765" y="35" text-anchor="middle" font-size="13" font-weight="600" fill="#8f5400">Kafka Broker</text>

      <!-- Step 01: Consumer Loop -> Snapshot Uploader -->
      <circle cx="28" cy="96" r="11" fill="#f2f2f5" stroke="#d2d2d7"/>
      <text x="28" y="100" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-weight="700" fill="#424245">01</text>
      <line x1="135" y1="96" x2="341" y2="96" stroke="#0071e3" stroke-width="1.7" marker-end="url(#seq-call)"/>
      <rect x="164" y="72" width="152" height="19" rx="4" fill="#ffffff"/>
      <text x="240" y="85" text-anchor="middle" font-size="12" font-weight="600" fill="#1d1d1f">upload_snapshot()</text>
      <rect x="174" y="101" width="132" height="18" rx="4" fill="#f2f2f5"/>
      <text x="240" y="114" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#424245">p=3, offset=120</text>

      <!-- Step 02 (Failure): Snapshot Uploader -> S3 -->
      <circle cx="28" cy="158" r="11" fill="#fdf1ef" stroke="#f5c6c0"/>
      <text x="28" y="162" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-weight="700" fill="#c53424">02</text>
      <line x1="345" y1="158" x2="546" y2="158" stroke="#c53424" stroke-width="1.7" marker-end="url(#seq-fail)"/>
      <text x="555" y="163" text-anchor="middle" font-size="14" font-weight="700" fill="#c53424">✕</text>
      <rect x="372" y="135" width="156" height="18" rx="4" fill="#fdf1ef"/>
      <text x="450" y="148" text-anchor="middle" font-size="12" font-weight="600" fill="#c53424">PutObject attempt 1</text>
      <rect x="394" y="163" width="112" height="18" rx="4" fill="#ffffff"/>
      <text x="450" y="176" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#c53424">Timeout after 5s</text>

      <!-- Step 03 (Self-call): Snapshot Uploader computes backoff -->
      <circle cx="28" cy="214" r="11" fill="#f2f2f5" stroke="#d2d2d7"/>
      <text x="28" y="218" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-weight="700" fill="#424245">03</text>
      <path d="M 345 204 H 392 Q 398 204 398 210 V 222 Q 398 228 392 228 H 350" fill="none" stroke="#0071e3" stroke-width="1.6" marker-end="url(#seq-call)"/>
      <rect x="406" y="200" width="214" height="32" rx="5" fill="#ffffff" stroke="#e5e5ea"/>
      <text x="414" y="214" font-size="11.5" font-weight="600" fill="#1d1d1f">compute_backoff_delay(1)</text>
      <text x="414" y="227" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#424245">sleep 180ms (full jitter)</text>

      <!-- Step 04 (Recovery): Snapshot Uploader -> S3 -> returns 200 -->
      <circle cx="28" cy="272" r="11" fill="#eaf7ef" stroke="#a7e0be"/>
      <text x="28" y="276" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-weight="700" fill="#1b7f46">04</text>
      <line x1="345" y1="266" x2="551" y2="266" stroke="#1b7f46" stroke-width="1.7" marker-end="url(#seq-ok)"/>
      <text x="450" y="259" text-anchor="middle" font-size="11.5" font-weight="600" fill="#1b7f46">PutObject retry (same key)</text>
      <line x1="555" y1="286" x2="349" y2="286" stroke="#1b7f46" stroke-width="1.5" stroke-dasharray="5 3" marker-end="url(#seq-ok)"/>
      <rect x="398" y="276" width="104" height="17" rx="4" fill="#ffffff"/>
      <text x="450" y="288" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#1b7f46">200 OK · etag</text>

      <!-- Step 05: Consumer Loop -> Kafka Broker -->
      <circle cx="28" cy="322" r="11" fill="#f2f2f5" stroke="#d2d2d7"/>
      <text x="28" y="326" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" font-weight="700" fill="#424245">05</text>
      <line x1="135" y1="322" x2="761" y2="322" stroke="#0071e3" stroke-width="1.7" marker-end="url(#seq-call)"/>
      <rect x="352" y="302" width="196" height="18" rx="4" fill="#ffffff"/>
      <text x="450" y="315" text-anchor="middle" font-size="12" font-weight="600" fill="#1d1d1f">commit_offset() after upload</text>
      <rect x="404" y="325" width="92" height="17" rx="4" fill="#f2f2f5"/>
      <text x="450" y="337" text-anchor="middle" font-size="10.5" font-family="ui-monospace, SFMono-Regular, Menlo, monospace" fill="#424245">p=3 → 120</text>

      <!-- Bottom actor boxes -->
      <rect x="61" y="346" width="148" height="32" rx="8" fill="#ffffff" stroke="#86868b" stroke-width="1.3"/>
      <text x="135" y="366" text-anchor="middle" font-size="12.5" font-weight="600" fill="#1d1d1f">Consumer Loop</text>
      <rect x="267" y="346" width="156" height="32" rx="8" fill="#f5f9ff" stroke="#0071e3" stroke-width="1.3"/>
      <text x="345" y="366" text-anchor="middle" font-size="12.5" font-weight="600" fill="#1d1d1f">Snapshot Uploader</text>
      <rect x="481" y="346" width="148" height="32" rx="8" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.3" stroke-dasharray="5 3"/>
      <text x="555" y="366" text-anchor="middle" font-size="12.5" font-weight="600" fill="#8f5400">S3 Object Store</text>
      <rect x="691" y="346" width="148" height="32" rx="8" fill="#fffaf0" stroke="#e2a83c" stroke-width="1.3" stroke-dasharray="5 3"/>
      <text x="765" y="366" text-anchor="middle" font-size="12.5" font-weight="600" fill="#8f5400">Kafka Broker</text>
    </svg>
  </div>
</div>
```

### Linear Flow Table (alternative for single-direction pipelines)

```html
<div class="diagram-frame">
  <div class="diagram-caption">
    <span>Pipeline — Parse, Validate, Transform</span>
    <span class="badge badge-muted">Current Flow</span>
  </div>
  <table class="data-table">
    <thead>
      <tr><th>#</th><th>Where</th><th>What happens</th><th>Output (sample)</th></tr>
    </thead>
    <tbody>
      <tr><td>1</td><td><code>parser.rs</code></td><td>Parses raw CSV rows into typed records.</td><td><code>Vec&lt;OrderRow&gt;</code> (120 rows)</td></tr>
      <tr><td>2</td><td><code>validator.rs</code></td><td>Rejects negative quantities and unknown SKUs.</td><td><code>ValidBatch</code></td></tr>
    </tbody>
  </table>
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
      <span class="gwt-k">Then</span><span class="gwt-v">the worker skips the commit; partition 3 remains at its previous committed offset</span>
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
- [ ] C4 diagrams (Sections 2 and 4) follow `c4model.com`: title names diagram type and scope, legend explains colors/borders/lines, dashed boundary frames the container/system, every element lists name + `[Type · Tech]` + responsibility, and arrows are unidirectional with intent and inter-container protocol.
- [ ] Sequence diagrams use inline SVG with actor lifelines, directional arrows, self-call loops, and dashed returns (or a 4-column flow table for linear pipelines) — never floating pills above a flat row list.
- [ ] Prose uses standard technical terms (no folk paraphrases or vague qualities like "locked down"), active voice, operation verbs (no "travels" / "in flight" / person verbs), no "may", and no "for now".
