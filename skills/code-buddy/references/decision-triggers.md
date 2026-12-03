# Decision triggers

A decision trigger is any choice that affects behavior, public contracts, reliability, or non-trivial internals.
When one comes up in either pass, the agent stops, adds an expanded **Open Decision Card** to Section 5 of the HTML
workbench (`references/html-visual-kit.md` § 5), and asks in the terminal for the user's call.

---

## Always stop for

| Kind | Examples |
|---|---|
| **Behavior not yet agreed** | A duplicate event, late/missing reply, crash between two steps, timeout, concurrent calls on the same key, empty or oversized input. Add it as a `Proposed` failure card in Section 3 with cause, mini-flow, invariant, and proposed handling (`references/ddd-event-modeling.md`). |
| **Default values and constants** | Buffer sizes, timeouts, batch sizes, retry counts, limits, backoff bases/caps. State what breaks if the number is much lower or much higher. |
| **Concurrency & lifecycle** | Mutex, channel, semaphore, actor, or atomic; `std` vs `tokio` mutex; spawn task vs run inline; bounded queue size; cancellation behavior. |
| **State representation** | Typestate (caller drives steps), enum state machine (events decide), or plain fields; what an invalid transition returns. |
| **Scope trade-offs** | Smallest version that meets today's need vs a fuller design; skipping or deferring an edge case, check, or method. |
| **Public API** | Type/method names, signatures, owned vs borrowed inputs, error variants, states made impossible by types. |
| **Dependencies & `unsafe`** | Any new crate, feature flag, or `unsafe` block. |
| **Performance trade-offs** | Added complexity for speed, fewer allocations, or a specialized data structure (state whether measured or assumed). |
| **Departures & problems** | Anything not covered by agreed scenarios/API; a failing lint/test that cannot be fixed within the agreed design; a library behaving differently than assumed. |
| **Files outside the change** | Build files, CI, config, other crates, docs. |

---

## Not triggers (do not stop for these)

Imports, standard derives, private helper decomposition that preserves agreed behavior, formatting, and obvious
local variable names following `skeptic-naming`. List them in one line under **"Small choices made without asking"**
inside the step's Build Tracker card so nothing lands silently.

---

## How to present a decision (HTML + thin terminal)

### On the HTML page (Section 5 — expanded `is-open-decision` card)

1. **First principles (2–3 sentences):** What must be true, which constraint forces it, and what breaks without it.
2. **Concrete toy example:** Small real values illustrating the problem.
3. **Skeptic rules that apply:** Load the mapped stages from `references/writing-with-skeptic.md` first and list the
   rules shaping the options.
4. **Side-by-side Option Cards (A / B / C, recommended first):** Each card gives:
   - What it does (with a small diagram/flow when the options differ in ownership, state, or concurrency)
   - Pros & cons
   - Which Skeptic rule it meets or breaks
   - **Reversibility:** easy (private, one place) vs costly (public API, wire/storage format)
   - Never include a fake *"do nothing"* option.
5. **Clear recommendation** explaining why the winner beats the alternatives.

### In the terminal (3–5 lines)

State which anchor was updated, summarize the recommendation in one sentence, and ask directly for the choice:

```text
Updated ~/code-buddy/2026-12-03-telemetry-s3-retry.html (#decision-buffer-wait).
Decision: How a send waits for buffer room.
- A (Recommended): tokio Semaphore (fair, cancel-safe, 4 GiB single-send cap)
- B: Mutex<usize> + Notify (no 4 GiB cap, custom wake-up/cancel-safety complexity)
Pick A, B, or tell me what to change.
```

### After the user decides

1. Collapse the decision card (`is-settled`, remove `open`).
2. Put the final choice and one-line reason in `<summary>` (e.g., `✓ Buffer backpressure → tokio Semaphore — fair waiting & cancel safety built in`).
3. Mark the chosen `.option-card` with `is-chosen`.
4. Update the topbar `Decisions` pill.

---

## Cadence rules

- **Pass 1 (Scenarios & Assumptions):** You may add a cohesive group of proposed failure scenarios (e.g., 3–6 failure
  cards for one action) to Section 3 in one turn so the user can see the whole picture visually and reply in one
  message (*"agree 1–3, retry on 4, drop 5"*).
- **Architecture, Public API & Pass 2 Decisions:** Present **one open decision at a time** unless two choices are
  tightly coupled and cannot be evaluated separately.
- **No quiz/teacher phrasing:** Never ask *"Do you see anything missing?"* or *"Can you spot the edge case?"*.
  Propose your best complete model, badge inferences as `Assumed`, and ask directly about concrete forks.
