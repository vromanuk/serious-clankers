---
name: pr-description
description: >
  Drafts or updates pull-request titles and descriptions from committed branch changes: why the
  change exists and its intuition, what changes, the flow when it changes, a review guide, risk
  and testing. Use when the user asks to write, draft, generate, update or refine a PR title or
  description, fill a PR body, summarize a branch for a PR, or refresh a description after new
  commits, even when they only say "PR body" or "write up this branch". Not for code review
  alone or commit messages.
spec_hash: 51c4757f17bb
---

# PR description

Write a PR a reviewer can act on: why it exists and the idea behind it, what changes, where to start reviewing, what can break, how it was tested.

## Workflow

1. **Read the committed changes.** Base = the branch the user named, else the default branch. Run `git merge-base HEAD <base>`, then `git log --oneline <merge-base>..HEAD`, `git diff --name-status <merge-base>...HEAD`, and read enough of `git diff <merge-base>...HEAD` to explain the change. Commit subjects alone are not enough. Ignore uncommitted edits unless the user asked to include work in progress.
2. **Updating an existing description:** first compare each of its sentences with the current diff and tell the user which ones no longer hold. Then rewrite.
3. **Read the ticket** when a key is in the branch, title or user text and a ticket tool is available. Use it for the need; do not paste it.
4. **Draft** with the rules below.
5. **Check the draft** before delivering, and fix what fails: every claim traces to the diff, the ticket or the user; `Why:` ends with the idea behind the change, for a fix as much as for a feature; the labels follow the shape below; `Risk:` is answered; sentences use active voice, operation verbs, and no "may"; a reviewer would miss each sentence if it were cut.
6. **Deliver** the title and the body, each in its own fenced block; give the body's fence four backticks, since `### Flow` has its own fence. The block marks where the description starts and ends, and copies exactly. To open or update the PR, write the body to a file and pass the file (`gh pr create --body-file`, `gh pr edit --body-file`), so the shell does not change backticks or line breaks.

## Shape

Fill the repo's PR template if it has one (`.github/PULL_REQUEST_TEMPLATE.md` or `.github/pull_request_template.md`): the labels go under its description heading, testing under its testing heading. Otherwise:

````text
## Summary

**Why:** <why the change is needed, then the intuition behind it>

**How:** <Adds X, which does Y; like Z, it builds on W>
- **<part, as the Flow or the code names it>:** <the decision there, and why>

**Risk:** <breaking change, authorization, data, deploy order — answered>

**Notes:** <optional: stack position, rejected alternative, feedback wanted, follow-ups>

---

### Flow
```text
<top-down diagram: entry point → steps → response, decisions as side branches>
```

---

### How to review

| | Where | Why |
|---|---|---|
| **1. Start with** | <the core> | <why it decides the outcome> |
| **2. Core logic** | <the most important part> | <what could go wrong there> |
| **3. Skim** | <mechanical parts> | <why they are safe> |

## Testing

<behaviors covered, where verified, what was not tested>
````

Write each label in bold (`**Why:**`), so the parts stand out in the rendered page. `### Flow` and `### How to review` are headings, so they show as sections in the page outline; they come last, so `Risk:` and `Notes:` do not render inside them. Keep the labels and their order, with no other labels (`Idea:`, `Changes:`) and no empty optional label: reviewers and review tools find each answer in the same place in every PR. The `---` lines set the diagram apart from the prose; they appear only with `### Flow`. Keep a blank line above each `---`: directly under a text line, Markdown turns that line into a heading.

## Title

Ticket key, a colon, then one sentence that starts with a verb and names what changes. In a repo with several components (services, crates, helm charts, packages), put the changed components between the key and the sentence:

```text
ABC-123: orders-api: Add request validation
ABC-456: metrics-common, metrics-api: Add a metric listing endpoint
```

A component is a part that is built, deployed or released on its own; a folder that groups files for several components (`platform/`, `infra/`) is not one. The scope names components only, never a team, a grouping folder or a change type (`payments:`, `infra:`, `feat:`), because it tells a reviewer which deployable part changes. When no changed file sits in a component's own directory, write no scope (`ABC-789: Add the alerts-api DNS record`); never make up a scope name. Decide the scope from these rules; do not copy the scope of older titles or commits, which often break them.

## Why

Why the change is needed and the intuition behind it, in the system's own names, before any mechanism. A bare statement of the gap ("the RPC returns UNIMPLEMENTED") is not a reason: say what it blocks. Write two short paragraphs: the need first, then the idea and its trade-off, so a reader can stop after the first. Open with the technical contract, never product framing ("v4 replaces v2 and v3 with one API"). When a picture of the idea is shorter than prose, end the second paragraph with a small fenced diagram:

```text
data files    one row per value               read by GetValues
index files   one row per metric per day      read by ListMetrics
```

- **Feature:** the missing technical contract (the RPC, endpoint, function or field, and what it returns today), what callers need it for, then the idea that makes the approach work and its trade-off ("a listing needs only the distinct metrics, which the small per-day index files already hold, so it stays cheap; a metric counts for its whole day"). Leave out a consequence the gap already makes plain ("clients cannot move to v4 until it serves the RPC").
- **Fix:** open with what the code does or fails to guarantee, as the precise mechanism ("the TCP connect blocks until the kernel stops retrying the SYN, ~2 min on Linux"), then the observed impact in a sentence as evidence, then the idea of the fix. Never open with an incident date.
- **Step toward a larger goal** (migration, cutover, teardown): open with one sentence naming the goal, then what blocks it and why.
- Replace team shorthand with plain words, or define it on first use.
- Never a file list or a description of the implementation.

## How

Open on the label's line with one or two sentences that name the main addition by its code name, say what it returns or does, and name the existing behavior or data it builds on: "Adds `MetricsService::list_metrics`, which returns the device's distinct metrics, sorted, in batches. Like the older API, it reads the per-day index files instead of the data files." Concrete names beat an abstract summary of the design. Never start with a bullet, and do not repeat the opening in the bullets. Then two to four full sentences or bullets on what changes for callers. Start each bullet with a bold lead that names the part it changes, as the `### Flow` diagram or the code names it (`**Request checks:**`, `**File lookup:**`, `` **`ResponseEncoder`:** ``), never a made-up label ("Checks first", "Shared runner"); order the bullets along the request path, so each maps to a step in the diagram. Each states a decision a reviewer should judge, readable without the diff.

- No noun-phrase fragments, file or commit lists, or details that code comments, values files, the ticket or the `### Flow` diagram already carry. A value belongs in `How:` only with the reason for it.
- An edge case belongs in `How:` only with a concrete example; "filters no row can match return one empty batch" means nothing without one. Otherwise leave it to the diagram or Testing.
- One step of a rollout or migration: make the plan a bullet, including when the new component starts being used.
- A refactor that only enables the change: one bullet on why it was needed and whether it changes behavior.

## Flow

Add `### Flow` when the change adds, removes or reorders a step on a request's path (a module, service or call to an outside system), even inside one service. Omit it when the steps stay the same, such as a new check inside one function. Put the diagram in a fenced `text` block, so its alignment survives rendering. Draw it top-down along one path, from the entry point to the response:

- One step per line, titled with the lead name of the `How:` bullet that covers it (`Request checks — MetricsService::list_metrics (metrics-common)`), so a reader sees the groups first and maps each bullet to a step. Mark the new or changed part.
- Each decision as a side branch with its outcome: a refusal and its status, an early return, a retry. Give a concrete example where the condition alone is unclear.
- For a restructuring, before and after.

```text
client ── ListMetrics ──► handler (metrics-api)
   ▼
Request checks — MetricsService::list_metrics (metrics-common)          new
   │     └─ filters with no value in common
   │        (name = A and name = B) ──► one empty batch, no file lookup
   ▼
File lookup (metrics-api): authorize the device, then list its index files
   │     └─ storage error or 10 s deadline ──► UNAVAILABLE
   ▼
Query — QueryEngine: distinct metrics over the files
   ▼
Encoding — ResponseEncoder ──► ListMetricsResponse messages
```

Use plain text, never Mermaid or another diagram language: plain text reads the same in the web view, email notifications and the terminal.

## How to review

Add it when the diff changes logic in three or more files, or has several commits with distinct changes; below that, a reviewer finds the core without help. Write a table of up to three rows, so the order and the places stand out:

| | Where | Why |
|---|---|---|
| **1. Start with** | the core of the change | why it decides the outcome |
| **2. Core logic** | the most important part | what could go wrong there |
| **3. Skim** | the mechanical parts | why they are safe |

## Risk

Always present, one or two sentences: does the change break a public API, protocol, config or stored data format (and what must callers change), change authentication or authorization, migrate data, or depend on a deploy order? When none applies, say so: "No breaking change; no change to authorization, stored data or deploy order."

## Testing

Which behaviors the tests cover (named by behavior, not "added tests"), where it was verified, a link to the ticket or PR with the evidence, and what was not tested when that matters. No command output, counts or step lists: they show that something ran, not which behavior it proves. For a config-only or deploy PR, point to the tests and verification of the code it deploys. Never a bare "N/A", "tested" or "no testing required". A check that was not run is not evidence: say it was not run.

## Wording

- **Active voice with the component, function or PR as the subject:** "Validates the request before looking up files", "Skips days whose files fail to list" (never "The request is validated", "Days are left out").
- **Avoid "may":** "may" blurs permission and possibility. Use "can" for capability or allowance, a noun phrase for limits ("10 s deadline"), or state the exact condition.
- **Operation verbs and familiar words:** use the terms the code and API already use, and the operation's verb: a client sends a request; a service returns rows, stores a value, requires a field, refuses a request. Never a person's verb ("asks", "knows", "wants", "answers", "sees", "lets").
- **Concrete, durable statements:** no metaphors, coined labels or vague qualities ("robust", "seamless", "properly"), no conversational phrasing ("whatever its timestamp", "however many"), no temporary status filler ("for now") or unguaranteed claims ("always set"). State the exact condition ("even when its rows fall outside the time range").
- **Short, natural sentences:** one idea per sentence, plain verb forms ("v4 replaces v2", never "v4 is to replace v2"). Split a sentence that carries two ideas.

## Never

- Filler, "please review" checklists, file or env-var inventories, commit-by-commit lists, raw metric dumps, reproduction commands, line counts. Point to the ticket or commit instead.
- Features, files, tests, deploys or checks the diff, the session or the user do not support.
- Implementing anything when only the description was asked for.

## Examples

Worked examples (small config change, feature across components with Flow and How to review, deploy step of a migration, fix with an enabling refactor): `references/examples.md`. Open it when drafting one of those kinds.
