# First-Thinking Principles, Intuition, and Technical Prose

## Contents

- [First-thinking principles](#first-thinking-principles)
- [Intuition before mechanism](#intuition-before-mechanism)
- [Where this applies in Pass 1 and Pass 2](#where-this-applies-in-pass-1-and-pass-2)
- [Literal technical prose](#literal-technical-prose)
- [Before and after exemplars](#before-and-after-exemplars)

Use this reference whenever you explain the existing system, justify a target boundary or public API (Pass 1),
frame an implementation decision, or walk through a code step (Pass 2).

---

## First-thinking principles

Every non-trivial design claim, boundary, API signature, and option card must survive five checks:

1. **Need → Constraints → Mechanism → What you would drop.**
   - **Need:** what job fails without this?
   - **Constraints:** what physical, runtime, or domain facts restrict us (memory cap, single-threaded poll loop,
     network timeouts, partition ownership, durability guarantee, SLO)?
   - **Mechanism:** the smallest rule or type shape that satisfies the need under those constraints.
   - **What you would drop:** what disappears if the need were smaller (e.g., if only one caller ever existed,
     you would drop the synchronization primitive).

2. **Separate constraints from design choices.**
   - **Constraints** bound any valid solution because of the OS, runtime, protocol, or existing system (*"S3 upload and Kafka offset commit are two remote calls with no shared transaction, so a crash or rebalance between them is unavoidable — writes must be idempotent"*).
   - **Design choices** are judgment calls the team can pick differently inside those constraints, trading off scope, risk, or ergonomics (*"We cap backoff at 30s and stop the partition after 5 minutes; we could instead drop the batch and alert"*).
   - Keeping constraints and design choices visibly apart tells the user which bounds must be respected and which trade-offs are open to debate.

3. **Follow the consequence chain from one root fact.**
   When several requirements share one root cause, show the chain instead of a flat bullet list:

   > `librdkafka` buffers unacknowledged records in process memory → a slow broker lets memory grow unbounded →
   > the kernel OOM-kills the pod → sends must reserve bytes before enqueueing → waiting sends must release
   > their wait cleanly if cancelled.

4. **Name the assumption that could be false.**
   Every design and every decision option rests on an assumption about load, payload size, failure rate, or
   callers. State it plainly — this is the **`Worse when`** field on every option card. A mechanism presented
   without the conditions under which it fails is a sales pitch, not engineering.

5. **Mark evidence vs assumptions.**
   Keep three things visibly apart: **verified from code/docs**, **measured**, and **`Assumed`** (badged on the
   page for the user to confirm).

---

## Intuition before mechanism

Lead every explanation — across both passes and inside each section — with the mental model before types,
signatures, or code.

### 1. Order inside any explanation

1. **What it is** — plain words anchored on something concrete in this codebase.
2. **Why it must be that shape** — the constraint that forces it.
3. **What breaks without it** — the concrete failure it prevents.
4. **How it works** — the mechanism, types, or code.
5. **What it costs** — the honest trade-off and when it gets worse.

### 2. Start from the simplest version

When a target boundary (Section 4) or implementation choice (Section 5) would look arbitrary if announced flat,
start from the simplest version a developer would write first and fix one failure at a time until the design
falls out:

- *Simplest version:* retry `put_object` in a tight loop 3 times on error.
- *What breaks:* synchronized retries amplify an S3 throttle storm; a hanging socket blocks forever without
  a per-attempt timeout; a rebalance during retry commits stale offsets.
- *What that requires:* per-attempt deadline + capped exponential backoff with full jitter + ownership check before
  commit.

### 3. Real familiar instances and toy values

Anchor intuition on real values from the domain (`partition=3, offset=120`, `limit = 1,000 B`, three `400 B`
sends) before reaching for metaphors. When an analogy helps, verify it and state where it breaks.

---

## Where this applies in Pass 1 and Pass 2

- **Section 2 (Existing System):** Add a **Physical & Runtime Constraints** block alongside the C4 map and
  current sequence diagram (verified memory limits, threading/async executors, durability invariants, external
  rate limits or timeouts) so constraints are visible before designing new behavior.
- **Section 4 (Target Design & Public Contract):** Open with a short **Why this design (Constraints & Design
  Choices)** block before the Target C4 map and signatures. Start from the simplest version, show what breaks, and
  show why the component boundary and public types are shaped this way.
- **Section 5 (Implementation Decisions):** Open every decision card with first-principles framing (constraint →
  what breaks), a concrete toy example, and include **`Worse when`** on every option card plus a small flow or
  ownership diagram whenever options differ in state, ownership, or execution thread.
- **Section 6 (Live Build Tracker):** Open each step card with **"Where we are"** (one compact flow line
  marking the piece being built inside the agreed architecture) and follow the focused code snippet with
  technical **"How it works"** bullets that explain non-obvious invariants (ownership, cancellation, locking,
  overflow guards, why a library primitive is used this way) while skipping obvious boilerplate.

---

## Literal technical prose

A developer who knows the language and general systems engineering—yet does not know this library or codebase—must follow every sentence on the first read.

- **Use standard technical terms.** Name concepts by their established terms (*untrusted input, bound parameters, compile-time SQL literal, authentication, authorization, mutex, semaphore, callback, idempotency key*). Avoid folk paraphrases (*"outside data"*, *"developer-written text"*), coined labels, and undefined acronyms.
- **Explain crate- and library-specific APIs by role first.** For an unfamiliar library primitive or crate term (such as `librdkafka`'s `opaque` or `tokio::sync::Semaphore`), state its role first, then give the library name in parentheses. Keep standard engineering terms direct.
- **Active voice with the component, type, or function as the subject.** Write *"The query builder passes untrusted input only through bound parameters"* and *"The compiler rejects unsanitized strings"*, avoiding passive constructions (*"files are opened"*, *"shift is clamped"*).
- **Operation verbs only.** Say what the code does: *returns, passes, binds, stores, calls, waits, copies, rejects, drops, frees*. Avoid motion metaphors (*travels, flows, hands back, packs, lives, plumbs, wires up, in flight*) and person verbs (*asks, knows, wants, answers, sees, lets*).
- **Avoid "may".** "May" blurs permission ("allowed to") and possibility ("might happen"). Use "can" for capability or allowance, a noun phrase for limits (*"4 GiB limit"*), or state the exact condition.
- **Concrete, durable claims.** Replace vague qualities (*"locked down"*, *"safe"*, *"hardened"*, *"robust"*) with the actual restriction or mechanism, and drop temporary status filler (*"for now"*).
- **One name per thing — the name in the code.** Use real type, field, and function names (`WriteSnapshot`, `UnacknowledgedSends`), avoiding opaque IDs (`C1`, `E2`, `D4`).
- **State why for every unusual mechanism.** When code bit-packs two integers, calls `SemaphorePermit::forget`, or clamps a shift amount, explain what invariant it preserves or what hazard it prevents.
- **Short sentences, one idea per sentence.**

---

## Before and after exemplars

```text
Unclear: Only SQL text our developers wrote can reach DuckDB; outside data travels only as bound
         parameters. DuckDB settings are already locked down (out of scope for now).

Clear:   Only compile-time SQL literals reach DuckDB; the query builder passes untrusted input
         exclusively through bound parameters, enforced by the type system. DuckDB settings
         restrict local file reads to /data and disable outbound network access.
```

```text
Unclear: librdkafka hands back one usize per record (its opaque value). Step 4 packs two things into it:
         the send's key in the high 32 bits and the record's index in the low 32 bits.

Clear:   When we enqueue a record in librdkafka, we attach a usize tag (librdkafka calls it opaque).
         librdkafka never reads this tag; it passes the tag back to the delivery callback with that
         record's result. We store two integers in it: the upper 32 bits hold the slot index of the
         send in UnacknowledgedSends, and the lower 32 bits hold the record's position in that send's
         slice. When a delivery result arrives, the callback indexes directly into the send and marks
         the record without a separate lookup table.
```
