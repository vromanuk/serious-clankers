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
| **Non-obvious runtime & error mechanisms** | Panic interception or unwind handling (`catch_unwind` / `AssertUnwindSafe` vs. a RAII `Drop` guard); detached or potentially leaked OS threads and blocking-to-timeout bridges (`thread::spawn` + `mpsc::recv_timeout`); splitting one deadline across sequential operations (including when remaining budget hits zero); any fallback path that weakens an agreed invariant (such as falling back to an unbounded wait if thread spawn fails). |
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

### On the HTML page (Section 5 — Decision Queue + expanded `is-open-decision` card)

When several decisions are lined up, place a compact **Decision Queue** table (`# | Decision | Status`) at the top of
Section 5 so open choices live in one place rather than scattering across earlier sections. Inside each open decision
card, lead visually and avoid walls of prose:

1. **Recommendation first (1–2 sentences):** State the recommended option and the single deciding factor right at the top of the card.
2. **Constraint & concrete toy example:** 2–3 tight sentences (or a compact horizontal consequence chain) naming the constraint and what breaks without handling it (`references/first-principles-and-prose.md`), plus small real sample inputs/outputs (a 2-row comparison table when outputs differ).
3. **Visual ownership/flow comparison:** Include a compact side-by-side inline SVG showing how boundaries, ownership, or execution threads differ across options (use `.option-flow` chips only for trivial linear calls).
4. **Compact Trade-off Matrix (A / B / C, recommended first):** Compare only real alternatives (omit fake *"do nothing"* options) across scannable rows with 3–8 word cells:
   - What changes & who owns what
   - Key domain trade-off rows
   - **Worse when:** the concrete condition or false assumption under which each option degrades or breaks
   - **Change later:** easy (private, one place) vs costly (public API, wire/storage format)
5. **Collapsed Skeptic audit footer:** Load the mapped stages from `references/writing-with-skeptic.md` first and place the rule-by-rule check (which loaded rule each option meets or breaks) inside a closed nested `<details>` footer (*"Skeptic rules checked"*) so citations stay auditable without blocking the reader ahead of the options.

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

1. Switch `is-open-decision` → `is-settled`, remove `open`, and refresh the **Needs Your Input** strip.
2. Put the final choice and one-line reason in `<summary>` (e.g., `Buffer backpressure → tokio Semaphore — fair waiting & cancel safety built in`).
3. Mark the winning `.option-card` with `is-chosen`.

---

## Cadence rules

- **Pass 1 (Scenarios & Assumptions):** Add a cohesive group of proposed failure scenarios (e.g., 3–6
  cards for one action) to Section 3 in one turn so the user sees the full picture and can reply in one message
  (*"agree 1–3, retry on 4, drop 5"*).
- **Architecture, Public API & Pass 2 Decisions:** Present **one open decision at a time** unless two choices are
  tightly coupled and must be evaluated together.
