# Decision triggers

A decision trigger is any choice that affects behavior, public contracts, reliability, or non-trivial internals.
When one comes up in either pass, stop, add an expanded **Open Decision Card** to Section 5 of the HTML workbench
(`references/html-visual-kit.md` § 6), and ask in the terminal for the user's call.

---

## Always stop for

| Kind | Examples |
|---|---|
| **Behavior not yet agreed** | Duplicate event, late/missing reply, crash between two steps, timeout, concurrent calls on the same key, empty or oversized input. Add a `Proposed` failure card in Section 3 (`references/ddd-event-modeling.md`). |
| **Default values and constants** | Buffer sizes, timeouts, batch sizes, retry counts, limits, backoff bases/caps. State what breaks if the number is much lower or much higher. |
| **Concurrency & lifecycle** | Mutex, channel, semaphore, actor, or atomic; `std` vs `tokio` mutex; spawn task vs run inline; bounded queue size; cancellation behavior. |
| **State representation** | Typestate (caller drives steps), enum state machine (events decide), or plain fields; what an invalid transition returns. |
| **Scope trade-offs** | Smallest version that meets today's need vs a fuller design; deferring an edge case, check, or method. |
| **Public API** | Type/method names, signatures, owned vs borrowed inputs, error variants, states made impossible by types. |
| **Dependencies & `unsafe`** | Any new crate, feature flag, or `unsafe` block. |
| **Performance trade-offs** | Added complexity for speed, fewer allocations, or a specialized data structure (mark whether measured or assumed). |
| **Departures & problems** | Anything outside agreed scenarios/API; a failing lint/test that requires changing the agreed signature; a library behaving differently than assumed. |
| **Files outside the change** | Build files, CI, config, other crates, docs. |

---

## Not triggers (do not stop for these)

Imports, standard derives, private helper decomposition that preserves agreed behavior, formatting, and obvious
local variable names following `skeptic-naming`. List them in one line under **"Small choices made without asking"**
inside the step's Build Tracker card so nothing lands silently.

---

## Decision Card contract (HTML + thin terminal)

### On the HTML page (Section 5 — expanded `is-open-decision` card)

1. **First principles (2–3 sentences):** Constraint → what breaks without handling it → what is fixed by constraints vs. open as a design choice
   (`references/first-principles-and-prose.md`).
2. **Concrete toy example:** Small real values illustrating the problem.
3. **Skeptic rules that apply:** Load the mapped stages from `references/writing-with-skeptic.md` first and cite
   the rules shaping the options.
4. **Side-by-side Option Cards (A / B / C, recommended first):** Each card includes:
   - What it does, plus a `.option-flow` mini-diagram whenever options differ in ownership, state, or execution thread
   - **Pros & Cons**
   - **Worse when:** the concrete condition or false assumption under which this option degrades or breaks
   - **Skeptic:** which loaded rule it meets or breaks
   - **Change later:** easy (private, one place) vs costly (public API, wire/storage format)
   - Only real alternatives (omit fake *"do nothing"* options)
5. **Clear recommendation** explaining why the winner beats the alternatives.

### In the terminal (3–5 lines)

State the updated file and anchor, give the one-line summary of each option, and ask directly for the choice:

```text
Updated ~/code-buddy/2026-12-03-telemetry-s3-retry.html (#decision-buffer-wait).
Decision: How a send waits for buffer room.
- A (Recommended): tokio Semaphore (fair, cancel-safe; worse if single send > 4 GiB)
- B: Mutex<usize> + Notify (no 4 GiB cap; worse under select!/timeout cancellation)
Pick A, B, or tell me what to change.
```

### After the user decides

1. Switch `is-open-decision` → `is-settled` and remove `open` (topbar `Decisions` pill updates automatically).
2. Put the final choice and one-line reason in `<summary>` (e.g., `Buffer backpressure → tokio Semaphore — fair waiting & cancel safety built in`).
3. Mark the winning `.option-card` with `is-chosen`.

---

## Cadence rules

- **Pass 1 (Scenarios & Assumptions):** Add a cohesive group of proposed failure scenarios (e.g., 3–6
  cards for one action) to Section 3 in one turn so the user sees the full picture and can reply in one message
  (*"agree 1–3, retry on 4, drop 5"*).
- **Architecture, Public API & Pass 2 Decisions:** Present **one open decision at a time** unless two choices are
  tightly coupled and must be evaluated together.
