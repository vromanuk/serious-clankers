# Skeptic Comments

## Intent

Stage 7 of skeptic: fewer comments, each worth reading. The default verdict on a comment is deletion; a comment stays only when it states a reason, a caller contract, a hazard or a special value that the code does not show, and what stays is short, precise and in the right place. Not naming, composition, or hard bans.

## Triggers

- **SHOULD** apply when skeptic runs stage 7, or the user asks only for comment review.
- **SHOULD NOT** apply as a substitute for the full skeptic pipeline.

## Behaviors

### Behavior: Why not what; necessary comments

The agent SHALL flag restating and unnecessary comments, prefer *why* / benefit / rejected alternative or clearer code, and SHALL apply the comment review checklist (clear English; simplify unclear code; short *what* OK for regex/hard algorithms; keep decision/scar info). The agent SHALL flag module or API docs that state design rules without explaining why when that rule is a non-obvious choice. The agent SHALL flag public docs that describe internal mechanisms callers do not need.

#### Scenario: Obvious restatement

- **GIVEN** a comment such as “find the element in the vector” above a clear find/contains check
- **WHEN** reviewing comments
- **THEN** the agent flags it as stating the obvious

#### Scenario: Rule without why

- **GIVEN** a module `//!` that only states “clients query views, not raw keys” (or similar) with no benefit or alternative explained
- **WHEN** reviewing comments
- **THEN** the agent flags it and prefers intuition + why + rules that follow (`comments.md` template)

#### Scenario: Implementation detail in public docs

- **GIVEN** a `///` on a public `is_ready()` that explains its internal state machine instead of what "ready" means to callers
- **WHEN** reviewing comments
- **THEN** the agent flags it and asks for caller-visible meaning in the doc, with the internals moved into the body

#### Scenario: Public fallible function without an errors section

- **GIVEN** a new `pub fn write_snapshot(...) -> Result<(), SnapshotError>` whose doc says only what it writes, while `SnapshotError` has a retryable `Timeout` and a non-retryable `Rejected`
- **WHEN** reviewing comments
- **THEN** the agent asks for a `# Errors` section that lists both variants, when each happens, and whether retrying helps

### Behavior: Fewer comments; examples over explanation

The agent SHALL apply a deletion test to every comment in the diff: keep it only when it states something the item's name, its type, the code next to it or a test does not already show (a reason, a contract a caller acts on, a hazard, a special value). A comment that fails the test SHALL be flagged for deletion, not for rewording. When a comment explains a rule or a contract in prose and one given/expected example would show it, the agent SHALL suggest the example instead.

The default verdict is deletion. The agent SHALL also flag for deletion or cutting:
- a doc on a private or crate-internal item (`fn`, `pub(super)`, `pub(crate)`) that has no reason, hazard or special value;
- a doc that lists the item's arguments or fields, or narrates its steps;
- a pointer to other code that goes stale when that code moves (“as `build_responses` makes them”, “the states are in `query_states`”);
- a metaphor or informal verb where a technical term exists (“rows lent one at a time”, “read on demand”);
- a `# Errors`, `# Panics` or `# Examples` section on an item that is not public outside its crate.
A kept function doc SHALL be at most two lines of prose, plus given/expected examples; a private module's `//!` SHALL be at most three lines unless it shows a multi-step flow; a public module follows the `comments.md` template. When a long comment holds one reason, the agent SHALL suggest cutting it to that reason.

#### Scenario: Doc lists a private function's arguments

- **GIVEN** `/// The file lookup: the metadata service client, the ECU narrowing, the file limiter and the caching settings.` above a private builder that takes those arguments
- **WHEN** reviewing comments
- **THEN** the agent flags it for deletion, keeping at most the one condition a caller cannot see (“has a registry only when `s3_client` is given”)

#### Scenario: Stale pointer to other code

- **GIVEN** a module doc ending “the states a query moves through are in `query_states`, and a listing's in `listing_states`”
- **WHEN** reviewing comments
- **THEN** the agent flags the pointer for deletion: module names and imports already show it, and the sentence goes stale when a module moves

#### Scenario: Errors section on a crate-internal function

- **GIVEN** a `pub(crate) fn` with a `# Errors` section
- **WHEN** reviewing comments
- **THEN** the agent flags the section: contract sections belong on items public outside the crate

#### Scenario: Doc restates a private helper's name

- **GIVEN** `/// Refuses a column whose values cannot be grouped, such as JSON.` above `fn refuse_ungroupable_column`
- **WHEN** reviewing comments
- **THEN** the agent flags the doc for deletion: the name and the error text already say it

#### Scenario: Prose where an example is shorter

- **GIVEN** `/// One violation per failure, at its position in the request field, so the client sees every wrong item at once.` above a function that turns `("group_by", [(1, msg)])` into violations
- **WHEN** reviewing comments
- **THEN** the agent suggests one line of why plus a given/expected example (`given: "group_by", [(1, "unknown column")]` / `expected: one violation on group_by[1]`)

#### Scenario: Doc narrates what the code does

- **GIVEN** a doc that lists each step of a function's body or repeats the SQL it builds
- **WHEN** reviewing comments
- **THEN** the agent flags it for deletion, keeping at most the one reason a reader could not recover from the code

### Behavior: Precise wording

The agent SHALL flag comments that paraphrase where a standard technical term exists or where the code already has a word for the idea, that use a vague quality instead of naming the behavior, that use “may” (ambiguous between permission and possibility) instead of “can”, a noun phrase, or the exact condition, that document a safety type without the threat it stops, or that state behavior of other code without it having been checked, and SHALL suggest wording per `comments.md` § Precise wording.

#### Scenario: Paraphrase instead of the term

- **GIVEN** a module doc “Whether a Client may connect, and what each of its Queries may do.” on code that verifies tokens and checks statements
- **WHEN** reviewing comments
- **THEN** the agent flags it and suggests naming authentication and authorization and how each is applied

#### Scenario: A person's verb for a system

- **GIVEN** a README line “the service answers questions about your orders” or a test comment “the server answers the next query”
- **WHEN** reviewing comments and docs in the diff
- **THEN** the agent flags it and suggests the operation's verb (“returns order records matching a filter”, “the server returns rows from the newer file”)

#### Scenario: Metaphor for a technical mechanism

- **GIVEN** `/// Rows lent one at a time, as DuckDB returns them.`
- **WHEN** reviewing comments
- **THEN** the agent flags “lent” and either suggests the technical term (“borrowed”, “valid until the next call”) or deletion when the signature already shows the lifetime

#### Scenario: Conversational phrasing

- **GIVEN** a doc “every row counts, whatever its timestamp”
- **WHEN** reviewing comments
- **THEN** the agent flags “whatever” and suggests the exact condition (“even when its timestamp is outside the time range”)

#### Scenario: Vague quality

- **GIVEN** a type documented as “the locked-down database”
- **WHEN** reviewing comments
- **THEN** the agent flags “locked-down” and asks which settings make it so and what they refuse

#### Scenario: Ambiguous “may”

- **GIVEN** a doc “the caller may retry with the same key” or “a header name may be at most 64 KiB”
- **WHEN** reviewing comments
- **THEN** the agent flags “may” and suggests “can” for allowance, a noun phrase for a limit, or the exact condition

### Behavior: Familiar words, why, and statements that stay true

The agent SHALL flag a comment that names an existing idea with a new phrase instead of the words the code, the API or nearby docs already use; a field or API doc that restates what the item is instead of why a caller needs it; inverted or unnatural word order; the passive voice where the item can be the subject of an active verb; a rule repeated on several items instead of stated once where it applies; and a statement that does not hold on the wire, depends on how the code is built today, or reports a temporary status. Limits SHALL be phrased so they stay true when the implementation improves.

#### Scenario: New phrase for an existing idea

- **GIVEN** a proto field `series_name_column` documented as “Names what a row measures”, while the rest of the API speaks of signal tables and filters
- **WHEN** reviewing comments
- **THEN** the agent flags the new phrase and suggests a doc in the API's own words (“On a signal table, GetHistory needs a filter on this column.”)

#### Scenario: What instead of why

- **GIVEN** `// The columns GetHistoryRequest.target sets.` above `repeated string partition_key`
- **WHEN** reviewing comments
- **THEN** the agent flags it as restating the field and suggests why a caller needs it (“target needs a value for each of these columns.”)

#### Scenario: Inverted word order

- **GIVEN** `// The table described.`
- **WHEN** reviewing comments
- **THEN** the agent suggests natural order (“The requested table.”)

#### Scenario: Passive voice

- **GIVEN** `/// A name the table does not have is left out.` above a function that filters column names
- **WHEN** reviewing comments
- **THEN** the agent suggests the active voice with the function as the subject (“Skips names the table does not have.”)

#### Scenario: Rule repeated across messages

- **GIVEN** “not accepted in filters, group_by or select” on a response field, while the request's filter, group_by and select fields already state their accepted columns
- **WHEN** reviewing comments
- **THEN** the agent flags the copy for deletion, keeping the rule only where the request applies it

#### Scenario: Statement that does not hold or will change

- **GIVEN** an API doc claiming a map field is ordered, a field “always set”, “a column the table cannot list by is UNIMPLEMENTED” (true only for the columns stored today), or “returns UNIMPLEMENTED for now”
- **WHEN** reviewing comments
- **THEN** the agent flags each for deletion, or for rewording as a limit that stays true (“the response can include combinations from outside the range”)

### Behavior: Settings and numbers explained

The agent SHALL check docs on settings (config fields, builder methods) for what the setting controls, what happens at the limit, special values, relations to other limits, and the default, and SHALL flag setting docs that tell the incident behind the setting instead of its general behavior. On a public constant (`pub const`), the doc SHALL open with a noun phrase as in the Rust standard library and Tokio (“The maximum number of …”, “The maximum length of …”), include the unit when the type and name omit it, and state what happens past the limit when callers can hit it. On a private or crate-internal constant (`const`, `pub(crate) const`), the agent SHALL apply the deletion test: skip restating the name or the nearby refusal check, and keep only the reason for the value, a non-obvious scope, or coupling to sibling constants. The agent SHALL flag chosen numbers (defaults, constants, literals) whose value has no stated reason or only a provenance note.

#### Scenario: Public limit constant phrased with “may” and no consequence

- **GIVEN** `/// Permits a semaphore may hold.` above `pub const MAX_PERMITS: usize = usize::MAX >> 3;`
- **WHEN** reviewing comments
- **THEN** the agent flags “may” and suggests a noun phrase (“The maximum number of permits a semaphore can hold.”) plus what happens when exceeded (as in `tokio::sync::Semaphore::MAX_PERMITS`)

#### Scenario: Internal limit constant restates the name without a reason

- **GIVEN** `/// The longest header name a parser may hold.` above `const MAX_HEADER_NAME_LEN: usize = (1 << 16) - 1;`
- **WHEN** reviewing comments
- **THEN** the agent flags “may” and the missing reason, and suggests explaining why this value is chosen (e.g. fits offsets in `u16`) without restating the nearby refusal check

#### Scenario: Timeout doc tells the incident

- **GIVEN** a `connect_timeout` field doc that describes a server restart, replicas, and retrying elsewhere, but not what happens when the timeout is reached
- **WHEN** reviewing comments
- **THEN** the agent flags it and suggests: what the timeout limits, what fails at the limit, and a link to the default

#### Scenario: Constant copied from another implementation

- **GIVEN** `// The current constant values were picked from another implementation.` above `const DISPLACEMENT_THRESHOLD: usize = 128;`
- **WHEN** reviewing comments
- **THEN** the agent flags that provenance alone is not a reason and asks what the value is derived from or what breaks if it changes

### Behavior: Docs of renamed or changed items

The agent SHALL re-read the doc comment of every function or type the diff renames or whose behavior it changes, even when the diff does not touch that comment, and SHALL flag a doc that no longer describes what the item does.

#### Scenario: Renamed function keeps a doc about something else

- **GIVEN** a diff that renames `find_distinct_columns` to `check_unique_columns`, and the unchanged doc above it describes the time column instead of the duplicate check the function does
- **WHEN** reviewing comments
- **THEN** the agent flags the doc as stale and suggests one that states the result and each way the function fails

### Behavior: Design headers

The agent SHALL flag design headers that only restate types or only restate the function name and SHALL prefer purpose (with why when the shape is a choice) + given/expected without type lines.

#### Scenario: Type-line design header

- **GIVEN** a comment that is only a type signature above a function
- **WHEN** reviewing comments
- **THEN** the agent flags it

### Behavior: Verdict report

The agent SHALL report each flagged comment in a table with the columns `#`, `Where`, `Comment`, `Verdict` and `Why`, where the verdict is one of Delete, Cut to (with the kept text) or Example (with the given/expected lines), followed by one line on what was kept. The agent MUST NOT edit comments before the user picks which findings to apply.

#### Scenario: Review of a diff with weak comments

- **GIVEN** a diff that adds a doc restating a private function's name and a long doc holding one reason
- **WHEN** the user asks for a comment review
- **THEN** the report lists the first as Delete and the second as Cut to the reason, and no file is changed

## Constraints

### Constraint: Stage boundary

The agent MUST NOT expand this stage into naming, composition, architecture, or a full hard-rule walk.

<!-- skillet-version: 1.7.0 -->
