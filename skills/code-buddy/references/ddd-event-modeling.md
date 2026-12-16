# Event-Driven Behavior Modeling (DDD + EventStorming, drawn as sequence diagrams)

## Contents

- [Core principle](#core-principle)
- [EventStorming vocabulary on a sequence diagram](#eventstorming-vocabulary-on-a-sequence-diagram)
- [Step-by-step Pass 1 modeling flow](#step-by-step-pass-1-modeling-flow)
- [Light mode (stateless / pure tasks)](#light-mode-stateless--pure-tasks)

Sources: Anastasiia Tymoshchuk, *"Make Your Software Architecture Sexy with Domain Driven Design"* (Python Web Conf
2022) — EventStorming of user journeys, grouping into domains by business purpose (high cohesion, low coupling),
black-box messages in/out per use case, and C4 component views; Alberto Brandolini, *Introducing EventStorming*
(past-tense events, policies probed with *"always? immediately?"*); Adam Dymitruk, Event Modeling (views, commands,
events, Given/When/Then per slice).

Use this reference during **Pass 1 (Section 3: Event-Driven Scenarios)** to model happy paths, domain boundaries,
and failure cases visually before writing code or choosing internals.

---

## Core principle

Good architecture is **high cohesion and low coupling**. Draw what the system does in time order first, group
related behavior by business purpose, and count the arrows crossing between groups:

- **Few arrows between groups** → clean component boundaries and small public APIs.
- **Many arrows back and forth** → the split is wrong; move behavior until the cross-boundary arrows shrink.

Keep internal implementation choices (mutexes, crates, database schemas, thread pools) in Pass 2. Include two
technical realities in Pass 1 because they directly shape behavior and failure modes:

1. **External systems we depend on but do not control** (Kafka, S3, Payments API, another service).
2. **Physical and runtime constraints** verified in Section 2 (memory ceilings, single-threaded loops, durability
   invariants, external rate limits or SLO budgets).

---

## EventStorming vocabulary on a sequence diagram

The model is EventStorming; the drawing is a UML sequence diagram (`html-visual-kit.md` § 3), so every element has a fixed place on the diagram:

| EventStorming element | Naming rule | On the sequence diagram | Example |
|---|---|---|---|
| **Actor** (person, worker, scheduler starting the flow) | Role name | Left-most lifeline (person shape for people) | `Snapshot Consumer` |
| **View** (information read before deciding) | Noun phrase | A call that reads, with its reply drawn | `current_offset(p=3): 120` |
| **Command** (action requested) | Imperative verb | Call label | `WriteSnapshot` / `upload_snapshot(key)` |
| **Event** (fact that happened) | Past tense, same verb | Reply label, or an asynchronous send | `SnapshotWritten` |
| **Rule** (`Whenever X → Y`) | `Whenever X → do Y` | Self-call note on the lifeline that reacts | `Whenever SnapshotWritten → CommitOffsets` |
| **External** (system we do not build) | System name | Right-hand lifeline in its own amber lane, shape by kind | `S3`, `Kafka` |
| **Risk** (where a failure or edge case happens) | Concrete failure | Red band on the step that diverges | `reply lost after the write` |

Always put a concrete **sample value** on each message (`order=#42, pistachio`, `partition=3, offset=120`) so the diagram reads like a real trace.

---

## Step-by-step Pass 1 modeling flow

Draft the full model from the request and existing code first. Mark anything inferred (not verified in code or
stated by the user) with a `<span class="badge badge-assumed">Assumed</span>` badge, and ask only about real
forks or unverified assumptions.

### 1. Happy path (one sequence diagram, top → bottom)

Draw the happy path as one sequence diagram, using the vocabulary table above:

- Start from the trigger (the actor's lifeline, plus a view call if it reads something first) → command → event.
- Add a rule note where an event triggers another command (`Whenever OrderPlaced → CapturePayment`).
- Give every external system its own lifeline where the flow crosses a network or process boundary.
- **Probe every rule with *"always? immediately?"***:
  - Example (*Ice Cream NOW*): `Whenever OrderPlaced → CapturePayment`. Is payment captured immediately, or only
    after the shop accepts? If the shop can reject orders, capturing immediately forces a refund path. Put that
    fork in front of the user.

### 2. Domain grouping (cohesion & coupling check)

Group the happy path's behavior into business-purpose areas (components). A component does not need to be a single
contiguous run of steps on the diagram.

- Example (*Ice Cream NOW*): `Shop sign-up` → `Discovery` → `Ordering` → `Delivery` / `Reviews`, with `Ordering`
  talking to `[Payments]`.
- Show a compact C4/domain card view listing each area's **one-line purpose**, **data it owns**, and the **arrows
  crossing to other areas**. If two areas exchange many arrows, flag it and propose merging or re-cutting.

### 3. Systematic failure & edge-case derivation

Never invent a generic checklist of failures. Walk the happy path and inspect six concrete places where behavior
can diverge:

| Place on the happy path | Failures / edge cases it produces |
|---|---|
| **Call to an `EXTERNAL` system** | Timeout, error reply, reply lost after work succeeded (needs idempotency), slow reply, duplicate delivery/retry from the other side |
| **Gap between two steps** | Crash or restart between step A and step B, ownership moved (partition rebalance, lease lost), state changed by another caller in between |
| **A `RULE` (`Whenever X → Y`)** | `X` arrives twice, late, out of order, or never; `Y` fails after `X` was already recorded |
| **An input / command** | Empty, oversized, malformed, unauthorized, or violates a business constraint (e.g., pickup after closing) |
| **Shared state** | Two concurrent calls mutate the same key; a reader sees a half-finished update |
| **Time** | Deadline expires, clock jumps, window closes while an operation is running |

Draw the cases as sequence diagrams, covering every main state and outcome without one diagram per case (`html-visual-kit.md` § 3–4). Each case states:

1. **Cause** — the step, external call or gap where it diverges, and the condition (`[no reply in 5 s]`).
2. **Proposed handling** — what the system does instead, tagged `Proposed` until the user agrees (becomes `Agreed` after).
3. **Invariant protected** — the property that must always hold (`committed offset ≤ last offset in S3`).
4. **Given / When / Then** — a concrete example with toy values; once agreed, each becomes a test in Pass 2.

Also include a short **Explicitly Not Handled** callout listing cases considered and intentionally excluded (and
why), so nothing is dropped silently.

### 4. Black-box contracts (bridge to Section 4: Target Design & API)

Before touching Rust/language types, summarize each command and view as a black box:

- **In:** inputs with concrete sample values.
- **Out:** success outcome (the event or read result).
- **Caller-visible failures:** only the agreed failure cases the caller observes.

Example (*Ice Cream NOW*):
- `LocateNearbyShops` — **In:** `user_id=7, lat=52.52, lon=13.40` · **Out:** `shops [(id, name, distance_m)]`, nearest first · **Fails:** `LocationUnknown` → prompt user for location.

Example (*Kafka snapshot consumer*):
- `WriteSnapshotAndCommit` — **Happy:** poll records → upload snapshot to S3 → commit offsets up to snapshot's last offset.
- **Key failure:** `Partition revoked between S3 write and offset commit` → **Cause:** rebalance happens between two remote calls → **Handling:** skip commit; new owner resumes from last committed offset → **Invariant:** committed offset never passes what is safely in S3.

---

## Light mode (stateless / pure tasks)

When the feature has no state changing over time and no external IO (a parser, pure calculation, formatter, or
one-shot transform), keep Section 3 compact:

- Replace the sequence diagrams with a short 3-step input → rule → output flow.
- Replace failure diagrams with an **Input / Expected / Why this case** table (marking rows `Proposed`
  until agreed).
- State in one sentence why Light mode fits. Switch to full event modeling as soon as behavior depends on
  prior state or remote calls.
