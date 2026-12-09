# Comments that explain (why, not only what)

Comments exist for truths **names, types, and tests** do not make cheap: **why this design**, **what benefit**, **why not the obvious alternative**, hazards, ownership, scars.

A fact that is *true but unexplained* is still a weak comment. Stating a rule without the reason leaves the next engineer unable to judge when the rule still applies.

**Google ideas (any language) + review list:** `google-comments.md`  
**Design headers:** `design-headers.md`  
**Module shape (this file):** § Module docs  

## Contents

- The bar: why should I care / why this way?
- Precise wording
- Easy to understand at the use site
- Module docs (`//!`): template, examples, flow detail
- Function / type docs (`///`), contract sections on public items
- Body comments (`//`), scar at the right level
- Settings and numbers
- Coherence across modules
- Bad: states the obvious; dense comments
- Review checklist and flags

---

## The bar: answer “why should I care / why this way?”

| Weak | Strong |
|------|--------|
| States a rule or fact | States the rule **and** the reason or benefit |
| “Do X, not Y” | “Do X, not Y, **because** …; otherwise …” |
| Non-obvious *what* only | Non-obvious *what* **plus** *why it is that way* |
| Narrates the next line | Explains a decision the code cannot show |
| States a property (“synchronous”, “not `Sync`”) | States what the property means for the caller and what breaks if ignored |

Aligned with:

- **Google C++ Comments** — prefer higher-level **why** / intent over restating the next line; self-describing code first.  
- **Ousterhout** (*Philosophy of Software Design*) — comments **reduce complexity**; interface docs are part of the abstraction (what callers must know); implementation comments focus on **why**, not a play-by-play of **how**.  
- **Rust API Guidelines** — examples often show **why someone would use** the item, not only the mechanical *how* to call it ([C-EXAMPLE](https://rust-lang.github.io/api-guidelines/documentation.html)).  
- **rustdoc book** — first line places the crate/module in the ecosystem; then more detail and examples ([How to write documentation](https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html)).  
- **PEP 257** — summary line, then elaborate description (we add: elaboration includes **why** when the summary is a design choice).  
- **HTDP design recipe** — state **purpose** (what it does / why it exists for the problem) before implementation; examples make the contract checkable (same spirit as purpose + given/expected).  
- **explain-diff** (this pack) — lead with **intuition**, then reasons and tradeoffs, then mechanical detail.

### Still true (do not over-comment)

- Prefer **clear names and types** over a comment that only supplies a missing verb.  
- Do **not** restate the next line.  
- Dense and useful — not a blog post on every private helper.  
- Short *what* is OK for regex, dense bit/math, odd protocols — still add one *why* when the choice is non-obvious.

---

## Precise wording

A comment that is about the right thing can still fail by being vague. Write it in the field's own technical terms, so a reader can search for them and check them.

- **Name the mechanism by its standard term.** “Authentication” and “authorization”, not “whether a client may connect”. “A database view over the source files”, not “exposes it as a dataset”. `Send`/`Sync`, JWKS, `fsync` when those are what is meant.
- **Replace vague qualities with the actual behavior.** “Locked-down”, “hardened”, “safe”, “proper” hide what happens; name the setting and its effect (“file reads are allowed only under `/data`; outbound network access is off”).
- **Describe systems with the operation's own verb, not a person's.** A service does not “answer questions”, “ask”, “know”, “want”, “help”, or “let you”; it returns rows, sends a request, stores a value, requires a field, accepts a statement. This holds in READMEs, specs, and test comments too (“the server returns rows from the newer file”, not “answers the next query”; “a fake that never returns”, not “never answers”).
- **A safety type states the threat it stops.** Say what input it guards against, what goes wrong without it (with a concrete example), and why there is one type for it, not just what it does (“quotes a value”).
- **Avoid “may”.** “May” blurs permission (“allowed to”) and possibility (“might happen”). Use “can” for capability or allowance, a noun phrase for a limit (“The maximum number of …”), or state the exact condition (“When the buffer fills, …”).
- **Use the active voice, with the item as the subject.** “Skips names the table does not have”, not “A name the table does not have is left out”. The passive hides who acts and reads longer.
- **Lead with the subject, then the reason.** Open a doc with what the item is or does (“The connection pool shared by all requests…”), not with the code (“In a `Mutex` only because…”).
- **Check claims about other code before writing them.** Behavior of a library, runtime, or service (does a panic abort? does the API retry?) gets verified in its source or docs; a wrong claim misleads more than no comment.

Bad → good:

```rust
// Bad: paraphrase, no mechanism
//! Whether a client may connect, and what each of its requests may do.
// Good: standard terms, then how it plugs in
//! Authentication and authorization for API clients. On connect, `authenticate`
//! verifies the client's bearer token (a JWT); before each request runs, `authorize`
//! checks it against the permissions of the token's role.

// Bad: property without consequence
/// Synchronous: called from the database's worker threads, where there is no async runtime.
// Good: what an implementer must do, and why
/// Runs on a database worker thread, outside the Tokio runtime, while the client waits
/// for its connection: return using only data already in memory; never block on network I/O.

// Bad: what, not the threat
/// A value quoted as an SQL string literal.
// Good: the threat, an example, why one type
/// File names come from user uploads and can contain `'`. Pasted in raw,
/// `x'); DROP TABLE t; --` would end the literal and run as SQL; doubling each `'`
/// keeps it one string. Every such value goes through this type.
```

---

## Easy to understand at the use site

A reader should get intent **where it’s used** (or on the public `///` / module `//!`) without opening every body.

| On the public item (`//!` / `///`) | Inside the body (`//`) |
|------------------------------------|------------------------|
| Role, **why this shape**, how to use, contracts | Why this branch, order, or skip |
| Why not the obvious alternative (when it matters) | Hazard, “do not change to X” |
| Given/expected when useful | Tricky *how* only when needed |

| Kind | Put | Job |
|------|-----|-----|
| **Module / crate** | `//!` | Intuition + **why** + rules that follow + entrypoints + related + flow when multi-step |
| **Type / function** | `///` | Purpose (**what + why if non-obvious**), contracts, failure |
| **Body** | `//` | Non-obvious choices next to the hard line |

Prefer fixing unclear code over a long comment that apologizes for it.

---

## Module docs (`//!`) — template

A public (or crate-important) module should open with a `//!` block a stranger can use **without reading every item**.

Inspired by explain-diff’s “intuition first, then detail” — but **short** (about half a screen max for a typical module; crate root can be longer).

### Order (use what applies; skip empty sections)

```text
1. One-line role          — where this fits (rustdoc search line; no deep jargon)
2. Intuition               — high-level idea in plain words (toy picture OK)
3. Why / why not           — benefit of this shape; cost of the obvious alternative
4. Rules that follow       — invariants callers must respect (now they make sense)
5. Entrypoints             — start-here names + one phrase each
6. Related                 — sibling modules / out of scope
7. Flow / diagram          — only if multi-step; plain text/ASCII; hazards on the path
```

**Not required:** forced “owns / does not own” template, pure/shell stamps, essay history.

**First line:** one sentence a search/index can show — role of the unit ([rustdoc](https://doc.rust-lang.org/rustdoc/how-to-write-documentation.html)).

### Mental check before you ship the `//!`

1. Could a stranger answer “**why is it built this way?**” from the doc alone?  
2. If I deleted the rules and kept only the **why**, would the rules still be recoverable?  
3. Did I only list **what** we do without a **benefit** or a **rejected alternative**?

If (1) or (2) fail, the doc is still a fact sheet — fix it.

---

## Module examples

### Bad — rules without why (your shape)

```rust
//! Clients query views, not raw object keys. One view per dataset (schemas may differ
//! by writer — not one giant union).
```

True, but a new reader does not know:

- why views beat raw keys,  
- what breaks if they key by object id,  
- why one view per dataset instead of one mega-schema.

### Good — intuition + why + rules that follow

```rust
//! Read path for analytics datasets: clients query **views**, not object-store keys.
//!
//! **Idea:** each dataset exposes a stable query shape (a view). Writers can use
//! different on-disk layouts; the view is the contract clients depend on.
//!
//! **Why views (not raw keys):** keys and file layout change when we re-shard or change
//! codecs. Views keep readers stable so we can evolve storage without rewriting every
//! client. Benefit: cheaper migrations; fewer “wrong key” production bugs.
//!
//! **Why one view per dataset (not one giant union):** writers and datasets evolve on
//! different schedules. A single union schema forces every reader to understand every
//! writer’s quirks and breaks when any dataset adds a field. Separate views isolate change.
//!
//! **Rules:** query only through the dataset’s view API; do not construct object keys in
//! callers. Schemas can differ by writer — do not assume one row type across datasets.
//!
//! Entrypoints: `open_view`, `query_range`.
//! Cold-read benchmarks are `bench`; dataset statistics are `profile`.
```

### Good — purpose + why boundary + entrypoints (no multi-step flow)

```rust
//! Cold-cache read timing and result artifacts for the reporting queries.
//!
//! **Why separate from production paths:** production mixes object-store hydration, gRPC
//! pagination, and connection pools — those dominate latency and hide engine cost.
//! This module isolates DuckDB-cache-cold timing so benches measure the engine, not the fleet.
//!
//! **Caveat:** local "cold" is DuckDB-cache-cold only; OS page cache can still be warm
//! (do not treat local numbers as remote-cold).
//!
//! Entrypoints: `measure_profile`, `write_stats_json`.
//! Out of scope: object-storage hydration, gRPC pagination, production pools.
```

### Good — intuition + flow + hazard

```rust
//! Turn a `profile.json` into distribution-matched hive parquet at a chosen scale.
//!
//! **Idea:** treat the profile as a recipe for synthetic series; scale devices while holding
//! per-series rates so downstream queries see realistic cardinality.
//!
//! Values are a seeded random walk per (device, metric) series (reproducible benches).
//!
//! Entrypoints: `run` (write hive parquet under out_dir), `generate_output_reuse` (suite reuse).
//! Profiling is `profile`; cold reads are `bench`.
//!
//! ```text
//! GenerateRun::prepare → write_parquet → finish
//! (on failure, partial out_dir is left on disk — remove it yourself before re-running)
//! ```
```

### Flow detail

Prefer **named steps** with outcomes/hazards, not a bare name list:

```rust
//! ```text
//! connect_to_duckdb() → Connection
//!   → resolve parquet files (non-empty)
//!     → measure_profile → ParquetStats
//!       → write_stats_json (file + human summary)
//! ```
```

ASCII is fine. No Mermaid requirement (pack: plain text/ASCII diagrams).

---

## Function / type docs (`///`) — why when non-obvious

**Always:** what it does for the caller (purpose).  
**When the design is a choice:** one phrase of **why** or **why not the obvious alternative**.

```rust
/// Half-open read window from data range and optional span/end.
///
/// Uses end-exclusive bounds so adjacent windows tile without double-counting
/// the boundary sample (the usual bug with inclusive ends).
///
/// given: range min=0 max=200_000_000, no window, no explicit end
/// expected: start=0, end=200_000_001
fn window(...) -> Window { ... }
```

Design headers (purpose + given/expected, no type line): `design-headers.md`.  
Purpose line should not be only a synonym of the function name — include the **problem it solves** or the **non-obvious constraint** when one exists.

### Contract sections on public items (Rust)

A caller reads the `///` to decide how to call and what to handle, without opening the body. The parts of the
contract the signature does not show go in rustdoc's standard sections, so tools and readers find them in the same
place every time (Apollo's *Rust Best Practices*, chapter 8; [Rust API Guidelines C-FAILURE](https://rust-lang.github.io/api-guidelines/documentation.html#function-docs-include-error-panic-and-safety-considerations-c-failure)):

| Section | On | Says |
|---|---|---|
| `# Errors` | a public function that returns `Result` | which errors come back, and when; one line per variant a caller acts on |
| `# Panics` | a public function that can panic | the condition, so the caller can avoid it |
| `# Safety` | a public `unsafe fn` or `unsafe trait` | what the caller must guarantee |
| `# Examples` | a public type or function whose use is not obvious from the signature | a short doc test that compiles and runs (`cargo test --doc`; `cargo nextest` does not run doc tests) |

```rust
/// Writes one snapshot of `partition` to the bucket under `key`.
///
/// # Errors
///
/// - [`SnapshotError::Timeout`] when no response arrives within the client's request timeout;
///   nothing was stored, and the caller can retry with the same key.
/// - [`SnapshotError::Rejected`] when the bucket refuses the write (permissions, quota); retrying does not help.
pub async fn write_snapshot(&self, partition: Partition, key: &SnapshotKey) -> Result<(), SnapshotError> { … }
```

Clippy checks that the sections exist (`missing_errors_doc`, `missing_panics_doc`, `missing_safety_doc`;
`skeptic-conventions/references/lint-baseline.md`). This stage checks that they are **right**: every variant a
caller acts on is listed, the panic condition is real, the example runs.

---

## Body comments (`//`) — why this branch

```rust
// Workload key joins signals with a unit separator so one signal named "a,b"
// does not collide with two signals "a" and "b". Do not switch to comma join.
fn workload_key(...) -> String { ... }
```

```rust
// CREATE SECRET so keys are redacted in DuckDB errors/settings; map_err so our
// built SQL (which still contains literals) is not attached to the error chain.
conn.execute_batch(&secret)
    .map_err(|_| anyhow::anyhow!("failed to configure object storage credentials"))?;
```

```rust
// Stale writer must not overwrite newer state — generation check is the contract.
```

Ticket without the constraint is weak:

```rust
// Bad
// TICKET-123: skip cache

// Better
// OS page cache not cleared on local cold — use remote for true cold.
// Scar: local warm runs were misread as engine wins (TICKET-123).
```

---

## Scar at the right level

Compat / serde defaults belong on the **type or field** (and a test), not a vague module line:

```rust
/// `_spread` / `distinct_values` default to 0 so older profile.json files still load;
/// generate treats 0 as no per-signal variation / no quantization.
#[serde(default)]
pub(crate) frac_unchanged_spread: f64,
```

---

## Settings and numbers

A number in code or config is a decision. The reader needs to know what it limits and why it has this value. The model is HikariCP's pool settings ([README](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby), e.g. `connectionTimeout`, `maxLifetime`): each says what the setting controls, what happens at the limit, what special values mean, how it relates to other limits, and the default.

### Setting docs (config field, builder method)

In this order, skipping what does not apply:

1. **What it controls**, from the caller's side: who waits for what, or what is limited.
2. **What happens at the limit**: error returned, item dropped, connection closed.
3. **Special values**: what `0` / `None` means.
4. **Relations and bounds**: settings or outside limits it must stay below or above, and the smallest value that makes sense. A wrong relation fails silently, so this line is often the most valuable ("several seconds shorter than any infrastructure imposed connection time limit", HikariCP `maxLifetime`).
5. **Default**: the value, or a link to the default function/constant that explains it.

Units belong in the type (`Duration`) or the name (`_ms`); that is the naming stage (`HR-api-bare-quantity`). The doc repeats the unit only when neither carries it.

Describe the setting, not the incident that led to it. Replica layouts, deploy order, and outage timelines go in the PR or ticket; the doc states the general behavior the incident exposed, in precise terms ("the TCP handshake does not complete", not "gets no reply").

Bad: incident story, vague mechanism, deployment detail in a shared setting:

```rust
/// Longest wait for a new TCP connection to the server to open. When a server restarts, a
/// connection attempt can get no reply at all; without this limit it waits for the OS to give
/// up (about two minutes on Linux) and every request queues behind it until its
/// `request_timeout`, so callers see a long stall instead of a fast failure they can
/// retry, for example on another replica.
pub connect_timeout: Duration,
```

Good: controls → at the limit → default; the reason for the value sits on the default:

```rust
/// Maximum time to wait for a new TCP connection to the server to be established. If it is
/// not established in time, the attempt fails and the requests waiting on it fail with it,
/// instead of waiting until the OS gives up on the connection (about two minutes on Linux).
/// Defaults to [`default_connect_timeout`].
pub connect_timeout: Duration,

/// 1 second. A healthy in-cluster TCP connect takes milliseconds, so this is a wide margin.
/// Keep it well below `request_timeout`, or requests time out before the connect fails.
pub fn default_connect_timeout() -> Duration { Duration::from_secs(1) }
```

### Constants (limits, defaults, sentinels)

Public and internal constants serve different readers:

- **Public constants (`pub const`):** lead with a noun phrase as in the Rust standard library and Tokio (“The maximum number of …”, “The maximum length of …”), include the unit when the type and name omit it, and state what happens past the limit when callers can hit it (external callers cannot see the internal check). Avoid “may”.
- **Private and crate-internal constants (`const`, `pub(crate) const`):** the deletion test still applies. Skip restating the name or the nearby refusal check; document **why this value**, any **non-obvious scope**, or **coupling to sibling constants**.

Public constants (`tokio`, `std`):

```rust
// tokio::sync::Semaphore::MAX_PERMITS (public: noun phrase + value + consequence for callers)
/// The maximum number of permits which a semaphore can hold. It is `usize::MAX >> 3`.
///
/// Exceeding this limit typically results in a panic.
pub const MAX_PERMITS: usize = super::batch_semaphore::Semaphore::MAX_PERMITS;

// std::char::MAX_LEN_UTF8 (public: one-line noun phrase with unit)
/// The maximum number of bytes required to [encode](char::encode_utf8) a `char` to UTF-8 encoding.
pub const MAX_LEN_UTF8: usize = 4;
```

Internal constants (`tokio`, `http`, `rustls`, `hyper`):

```rust
// tokio::sync::batch_semaphore::Semaphore::MAX_PERMITS (internal counterpart: why this bit budget)
/// The maximum number of permits which a semaphore can hold.
///
/// Note that this reserves three bits of flags in the permit counter, but
/// we only actually use one of them. However, the previous semaphore
/// implementation used three bits, so we will continue to reserve them to
/// avoid a breaking change if additional flags need to be added in the
/// future.
pub(crate) const MAX_PERMITS: usize = usize::MAX >> 3;

// http::header::MAX_HEADER_NAME_LEN (representation reason: fits offsets in u16)
/// Maximum length of a header name
///
/// Generally, 64kb for a header name is WAY too much than would ever be needed
/// in practice. Restricting it to this size enables using `u16` values to
/// represent offsets when dealing with header names.
const MAX_HEADER_NAME_LEN: usize = (1 << 16) - 1;

// rustls::msgs::deframer::handshake::MAX_HANDSHAKE_SIZE (straight to why, no name restatement)
/// TLS allows for handshake messages of up to 16MB. We
/// restrict that to 64KB to limit potential for denial-of-
/// service.
const MAX_HANDSHAKE_SIZE: usize = 0xffff;

// hyper::proto::h1::decode::CHUNKED_EXTENSIONS_LIMIT (non-obvious scope)
/// Maximum amount of bytes allowed in chunked extensions.
///
/// This limit is currently applied for the entire body, not per chunk.
const CHUNKED_EXTENSIONS_LIMIT: u64 = 1024 * 16;

// tokio::runtime::time::entry::MAX_SAFE_MILLIS_DURATION (coupling to sibling sentinels)
/// The largest safe integer to use for ticks.
///
/// This value should be updated if any other signal values are added above.
pub(super) const MAX_SAFE_MILLIS_DURATION: u64 = STATE_MIN_VALUE - 1;
```

### Chosen values (defaults, tuning constants, literals)

Next to the value, say why this number: what it is derived from (a measurement, an upstream limit, a protocol constant, a ratio to another setting) and what goes wrong if it is much lower or higher. Provenance alone (“picked from another implementation”, “copied from the old config”, “recommended”) is not a reason; keep it only beside one. The reason lives once, at the default; the field doc links there instead of repeating it.

Bad: provenance only, so nobody can tell whether 128 or 512 is still right (from `http::header::map`):

```rust
// The current constant values were picked from another implementation. It could
// be that there are different values better suited to the header map case.
const DISPLACEMENT_THRESHOLD: usize = 128;
const FORWARD_SHIFT_THRESHOLD: usize = 512;
```

Good: derived from memory overhead or a protocol spec (from `h2::proto`):

```rust
// Approximately the memory occupied by one buffered DATA event. Payloads
// smaller than this consume more internal bookkeeping than useful data.
pub const DEFAULT_DATA_FRAME_OVERHEAD_THRESHOLD: usize = 256;

// RFC 9113#5.4.2 suggests ~1 RTT. We don't track that closely, but use a
// reasonable guess of the average here.
pub const DEFAULT_RESET_STREAM_SECS: u64 = 5;
```

---

## Coherence across modules

| Check | Fail when |
|-------|-----------|
| Why present | Module states rules with no reason or benefit |
| Cascade style | Modules mix unrelated flow styles with no pattern |
| Detail level | Sibling private modules: one essay, next empty |
| Entrypoints missing | Multi-entry module with no “start here” names |
| Names match code | Flow still uses old function names |
| Placement | History only on module; `#[serde(default)]` fields have no note |
| No empty templates | Forced “owns / does not own” or pure/shell labels on every doc |

---

## Bad — states the obvious (or unexplained rule)

Same as Google: do not describe what the next line already says. Prefer **why**, or make the code self-describing (see `google-comments.md`).

```rust
// Loop over files
for f in files {
    // Get the name
    let name = f.name();
```

Also bad at module level: only a bare rule list (see “Bad — rules without why” above).

---

## Dense comments (when they help)

Prefer a short block that changes how you **call or change** the code (caller obligations, negative space, policy, **rejected alternative**) over many lines that narrate the algorithm (“// increment i”).

---

## Review checklist (comments stage)

1. Clear English?  
2. Needed at all? Deletion test: does it say anything the name, the type, the nearby code or a test does not? If not, delete it (or rename / simplify code)  
3. **Why / benefit / why-not**, not only **what** or a bare rule?  
4. Module `//!`: role + intuition + why when the shape is a design choice; entrypoints; flow if multi-step?  
5. Body does not re-paste the public blurb?  
6. Unclear code → simplify first?  
7. Short *what* only for regex/hard math when needed? Would one given/expected example replace a paragraph of explanation?  
8. Settings, constants, and chosen numbers: settings state controls / at the limit / special values / relations / default; public constants open with a noun phrase and state consequences past the limit; internal constants state why this value / non-obvious scope / sibling coupling; chosen numbers state why (§ Settings and numbers)?  
9. Precise wording: standard technical terms, actual behavior instead of vague qualities, the operation's verb instead of a person's, threat stated for safety types, no “may”, active voice, subject first, claims about other code checked (§ Precise wording)?  
10. Public Rust items: `# Errors` lists the variants a caller acts on and when each happens; `# Panics` states the condition; `# Safety` states what the caller must guarantee; examples run as doc tests (§ Contract sections on public items)?  

### Flag

- Restates the next line  
- Doc on a private or crate-internal item with no reason, hazard or special value (default: delete)  
- Doc that lists arguments or fields, or narrates the body's steps  
- Pointer to other code that goes stale when it moves (“as `build_responses` makes them”)  
- Metaphor or informal verb where a technical term exists (“lent”, “on demand”, “whatever”)  
- Function doc over two lines of prose (examples excluded), or a private module's `//!` over three lines without a multi-step flow  
- `# Errors` / `# Panics` / `# Examples` on an item not public outside its crate  
- Module/API rule with **no why / benefit / alternative** when the rule is a design choice  
- Comment only needed because the code is overcomplicated  
- Body repeats full public blurb  
- Ticket-only with no constraint  
- Missing *why* on truly non-obvious code  
- Hard-to-read comment text  
- Setting doc that tells the incident instead of the behavior, or leaves out what happens at the limit  
- Chosen number with no reason, or provenance only  
- Public constant doc missing a noun phrase (“The maximum number of …”) or missing what happens past the limit when callers can hit it  
- Internal constant doc that restates the name or nearby refusal check without giving the reason, scope, or sibling coupling  
- “May” in comments or docs (use “can”, a noun phrase, or the exact condition)  
- Passive voice where the item can be the subject (“is left out” → “Skips”)  
- Public fallible function with no `# Errors`, or one that lists errors the function cannot return; public function that can panic with no `# Panics`; public `unsafe fn` with no `# Safety`  
- Paraphrase where a standard term exists; vague quality (“locked-down”, “safe”) instead of the behavior; a person's verb for a system (“answers questions”, “lets you”); safety type with no threat; claim about another library that was not checked  

Not a flag: short ownership, special values, concurrency, decision rationale, brief *what* on hard algorithms when it helps; tiny modules whose name already is the whole story; well-known protocol numbers (port 443); arbitrary test literals.
