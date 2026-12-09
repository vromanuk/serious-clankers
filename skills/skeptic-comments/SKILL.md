---
name: skeptic-comments
spec_hash: 1824aaea921e
description: >
  Reviews the code comments in a diff (stage 7 of skeptic): flags for deletion every comment the
  name, type, nearby code or a test already shows, keeps reasons, caller contracts, hazards and
  special values, and suggests given/expected examples over explanation. Use when skeptic runs
  stage 7, or when the user asks for a comment review or for fewer, better comments. Not for
  naming, composition or hard rules.
---

# Skeptic comments

Fewer comments, each worth reading. A comment that restates the code costs reading time and goes stale when the code changes, so the default verdict is **delete**; a comment stays only when it says what the code cannot.

## Workflow

1. **Collect** every comment the diff adds or changes, in code, tests, READMEs and specs. Add the doc of every function or type the diff renames or changes, even when the diff does not touch that doc: flag one that no longer describes the item.
2. **Deletion test** on each: does it state something the name, the type, the nearby code or a test does not (a reason, a contract a caller acts on, a hazard, a special value)? If not, the verdict is **Delete**. If it holds one reason inside a longer text, the verdict is **Cut** to that reason.
3. **Check what stays** against the rules below; suggest an **Example** where prose explains a rule that one given/expected example shows.
4. **Report** in the output format. Do not edit until the user picks what to apply.

## Delete or cut

- A doc on a private or crate-internal item (`fn`, `pub(super)`, `pub(crate)`) with no reason, hazard or special value.
- A comment that repeats the next line, lists arguments or fields, or narrates the body's steps.
- A pointer to other code that goes stale when that code moves ("as `build_responses` makes them", "the states are in `query_states`").
- `# Errors` / `# Panics` / `# Examples` on an item not public outside its crate.
- A rule with no reason, when the rule is a real design choice: ask for the reason or the rejected alternative instead.
- A rule repeated on several items: keep it once, where it applies (the request field), so the copies cannot drift apart.
- A statement that does not hold on the wire ("ordered" on a map), promises the future ("always set"), depends on how the code is built today ("a column the table cannot list by is UNIMPLEMENTED"), or reports a temporary status ("for now"). Delete it, or phrase the limit so it stays true when the implementation improves ("the response can include combinations from outside the range").

## What a kept comment must be

- **About why:** the reason, the benefit, or why not the obvious alternative. Hard-to-follow code → simplify the code first; a short *what* is fine for a regex or a hard algorithm.
- **Why the reader needs it, not what it is:** a field or API doc says what a caller does with the item or why it exists ("target needs a value for each of these columns"), not a restatement of its name ("the columns target sets").
- **In the words already used:** name an idea the way the code, the API and nearby docs already name it; a new phrase for an existing idea ("names what a row measures" for the series name column) makes the reader map two vocabularies.
- **Short, in plain word order:** a function doc is at most two lines of prose, plus given/expected examples; a private module's `//!` is at most three lines unless it shows a multi-step flow. Write it as a person says it ("The requested table", not "The table described"), in the active voice with the item as the subject ("Skips names the table does not have", not "A name the table does not have is left out").
- **Precise** (`comments.md` § Precise wording): standard technical terms; the actual behavior, never a vague quality ("locked-down"); the operation's verb, never a person's ("returns rows", not "answers questions"); avoid "may" (use "can", a noun phrase, or the exact condition); no metaphors ("rows lent", "read on demand") and no conversational phrasing ("whatever its timestamp"): state the exact condition. A safety type states the threat it stops. Claims about other code are checked.
- **In the right place:**
  - `///` on a type or function: how to use it, and why this shape when not obvious; what callers see, never internal mechanics (move those into the body).
  - `//!` on a public module: the `comments.md` template (role → intuition → why → rules → entrypoints → related → flow; skip empty parts).
  - `//` in the body: the tricky why next to the line; never a copy of the public doc.
  - Fields: the special values the type does not show.
- **Contract sections on items public outside the crate:** `# Errors` (each variant a caller acts on, and when), `# Panics` (the condition), `# Safety` (what the caller must guarantee), a doc-test example when use is not obvious. Clippy checks they exist; this stage checks they are right.
- **Settings, constants, and chosen numbers** (`comments.md` § Settings and numbers): settings state what they control, what happens at the limit, special values, relations to other limits, and the default; chosen numbers state why this value, never provenance alone. Public constants (`pub const`) open with a noun phrase as in std and Tokio ("The maximum number of …") and state what happens past the limit when callers can hit it. Private and crate-internal constants follow the deletion test: skip restating the name or nearby refusal check, and state why this value, any non-obvious scope, or coupling to sibling constants.
- **Design headers:** purpose (with why when the shape is a choice) and given/expected; no type line (`design-headers.md`).
- **TODOs:** an owner and context (`// TODO(ABC-123): remove after the v2 cutover`); a time-based one has a clear end condition.

## Output format

```text
## 7. Comments

| # | Where | Comment | Verdict | Why |
|---|---|---|---|---|
| 1 | `file.rs` `fn_name` | "<the comment, shortened>" | Delete | Restates the name. |
| 2 | `file.rs` `Type` | "<…>" | Cut to: "<the one reason>" | The rest narrates the body. |
| 3 | `file.rs` `fn_name` | "<…>" | Example: given … / expected … | Shorter than the prose. |
```

List only flagged comments; end with one line on what was kept and why.

## References

- `references/comments.md`: open when writing a replacement comment; it has bad/good pairs for module docs, function docs, body comments, settings and precise wording.
- `references/design-headers.md`: open when suggesting a given/expected example.
- `references/google-comments.md`: open for a language other than Rust, or when a finding needs an outside source.

## Do not

- Review naming (→ naming), how functions are split (→ conventions), absolute bans (→ hard-rules) or component ownership (→ architecture).
- Ask for long docs on private modules.
