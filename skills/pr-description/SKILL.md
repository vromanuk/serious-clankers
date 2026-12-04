---
name: pr-description
description: >
  Drafts or updates pull-request titles and descriptions from committed branch changes: why the
  change exists and its intuition, what changes, the flow when it changes, a review guide, risk
  and testing. Use when the user asks to write, draft, generate, update or refine a PR title or
  description, fill a PR body, summarize a branch for a PR, or refresh a description after new
  commits, even when they only say "PR body" or "write up this branch". Not for code review
  alone or commit messages.
spec_hash: f5bd9cde66aa
---

# PR description

Write a PR a reviewer can act on: why it exists and the idea behind it, what changes, where to start reviewing, what can break, how it was tested.

## Workflow

1. **Read the committed changes.** Base = the branch the user named, else the default branch. Run `git merge-base HEAD <base>`, then `git log --oneline <merge-base>..HEAD`, `git diff --name-status <merge-base>...HEAD`, and read enough of `git diff <merge-base>...HEAD` to explain the change. Commit subjects alone are not enough. Ignore uncommitted edits unless the user asked to include work in progress.
2. **Updating an existing description:** first compare each of its sentences with the current diff and tell the user which ones no longer hold. Then rewrite.
3. **Read the ticket** when a key is in the branch, title or user text and a ticket tool is available. Use it for the need; do not paste it.
4. **Draft** with the rules below.
5. **Check the draft** before delivering, and fix what fails: every claim traces to the diff, the ticket or the user; the labels follow the shape below; `Risk:` is answered; no sentence uses a person's verb for a system; a reviewer would miss each sentence if it were cut.
6. **Deliver** the body. To open or update the PR, write the body to a file and pass the file (`gh pr create --body-file`, `gh pr edit --body-file`), so the shell does not change backticks or line breaks.

## Shape

Fill the repo's PR template if it has one (`.github/PULL_REQUEST_TEMPLATE.md` or `.github/pull_request_template.md`): the labels go under its description heading, testing under its testing heading. Otherwise:

```text
## Summary

Why: <the missing contract and its consequence, then the intuition behind the change>

How: <2–4 sentences or bullets: what changes, by concern>

Flow: <only when a request path or component boundary changes>

How to review: <only for larger diffs>

Risk: <breaking change, authorization, data, deploy order — answered>

Notes: <optional: stack position, rejected alternative, feedback wanted, follow-ups>

## Testing

<behaviors covered, where verified, what was not tested>
```

Keep the labels and their order, with no other labels (`Idea:`, `Changes:`) and no empty optional label: reviewers and review tools find each answer in the same place in every PR.

## Title

Ticket key, a colon, then one sentence that starts with a verb and names what changes. In a repo with several components (services, crates, helm charts, packages), put the changed components between the key and the sentence:

```text
ABC-123: orders-api: Add request validation
ABC-456: metrics-common, metrics-api: Add a metric listing endpoint
```

A component is a part that is built, deployed or released on its own; a folder that groups files for several components (`platform/`, `infra/`) is not one. The scope names components only, never a team, a grouping folder or a change type (`payments:`, `infra:`, `feat:`), because it tells a reviewer which deployable part changes. When no changed file sits in a component's own directory, write no scope (`ABC-789: Add the alerts-api DNS record`); never make up a scope name. Decide the scope from these rules; do not copy the scope of older titles or commits, which often break them.

## Why

The missing contract and what it causes, in the system's own names; then one or two sentences of intuition: the idea that makes the approach work, before any mechanism.

- **Feature:** the value that is not available, the caller that cannot get it, then the idea that provides it ("reads the small per-day index files, as the older API does, so a listing stays cheap").
- **Fix:** open with what the code does or fails to guarantee, as the precise mechanism ("the TCP connect blocks until the kernel stops retrying the SYN, ~2 min on Linux"), then the observed impact in a sentence as evidence, then the idea of the fix. Never open with an incident date.
- **Step toward a larger goal** (migration, cutover, teardown): open with one sentence naming the goal, then what blocks it and why.
- Replace team shorthand with plain words, or define it on first use.
- Never a file list or a description of the implementation.

## How

Two to four full sentences or bullets on what changes for callers, grouped by concern (validation, storage, API), not by file. Each states a decision a reviewer should judge, readable without the diff.

- No noun-phrase fragments, file or commit lists, or details that code comments, values files or the ticket already carry. A value belongs in `How:` only with the reason for it.
- One step of a rollout or migration: make the plan a bullet, including when the new component starts being used.
- A refactor that only enables the change: one bullet on why it was needed and whether it changes behavior.

## Flow

Add `Flow:` only when the change alters a request path or crosses component boundaries. Draw one path in plain text (a sequence of calls between components, or before and after for a restructuring) and mark the new part. Use plain text, never Mermaid or another diagram language: plain text reads the same in the web view, email notifications and the terminal. Omit it for a change inside one component, where the diagram would show one box.

## How to review

Add it when the diff changes logic in three or more files, or has several commits with distinct changes; below that, a reviewer finds the core without help. Up to three bullets:

- **Start with** the core of the change, and why.
- **Look hardest at** the part most likely to be wrong, and what could go wrong.
- **Skim** the mechanical parts, and why they are safe.

## Risk

Always present, one or two sentences: does the change break a public API, protocol, config or stored data format (and what must callers change), change authentication or authorization, migrate data, or depend on a deploy order? When none applies, say so: "No breaking change; no change to authorization, stored data or deploy order."

## Testing

Which behaviors the tests cover (named by behavior, not "added tests"), where it was verified, a link to the ticket or PR with the evidence, and what was not tested when that matters. No command output, counts or step lists: they show that something ran, not which behavior it proves. For a config-only or deploy PR, point to the tests and verification of the code it deploys. Never a bare "N/A", "tested" or "no testing required". A check that was not run is not evidence: say it was not run.

## Wording

Technical, plain words. Describe systems with the operation's verb, never a person's: a client sends a request; a service returns rows, stores a value, requires a field, refuses a request. Never "asks", "knows", "wants", "answers", "sees", "lets". No metaphors, coined labels or vague qualities ("robust", "seamless", "properly").

## Never

- Filler, "please review" checklists, file or env-var inventories, commit-by-commit lists, raw metric dumps, reproduction commands, line counts. Point to the ticket or commit instead.
- Features, files, tests, deploys or checks the diff, the session or the user do not support.
- Implementing anything when only the description was asked for.

## Examples

Worked examples (small config change, feature across components with Flow and How to review, deploy step of a migration, fix with an enabling refactor): `references/examples.md`. Open it when drafting one of those kinds.
