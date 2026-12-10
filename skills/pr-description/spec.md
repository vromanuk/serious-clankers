# PR Description

## Intent

Make the agent write pull-request titles and descriptions a reviewer can act on: why the change exists and the idea behind it, what changes for callers, how the request flow changes when it does, where to start reviewing and the core logic, what can break, and how the change was tested. The same sections in the same order every time, inside the repository's PR template, so reviewers and automated reviewers can scan them.

Unguided agents invent freeform layouts, dump file lists, bury the need, narrate incidents instead of explaining the defect, describe mechanics a reviewer does not need, use vague or human-sounding wording for systems ("asks", "knows"), leave the risk unstated, and let the description go stale as commits are added. Reviewer tools (CodeRabbit, Sourcery, Qodo, Claude Code Review) converge on a short intent summary, a guide to where review effort belongs, explicit risk answers, and diagrams only when a flow changes; this skill applies those ideas in plain text.

## Triggers

- **SHOULD** apply when the user asks to write, draft, generate, update or refine a PR title or description, or to fill in a PR body.
- **SHOULD** apply when the user asks to summarize the branch or diff *for a PR* (not a free-form essay).
- **SHOULD NOT** apply when the user only wants a code review (use skeptic) without a PR write-up.
- **SHOULD NOT** apply when the user only wants a git commit message.
- **SHOULD NOT** apply when the user wants the feature implemented rather than described.

## Behaviors

### Behavior: Fixed label structure

The agent SHALL fill the repository's PR template when one exists (`.github/PULL_REQUEST_TEMPLATE.md` or `.github/pull_request_template.md`); otherwise it SHALL use the headings `## Summary` and `## Testing`. Under `## Summary` (or the template's description heading) the agent SHALL write these line-start labels, each in bold (`**Why:**`), in this order: `Why:`, `How:`, `Risk:`, then an optional `Notes:` (stack position, rejected alternative, the feedback wanted, follow-ups). After them come the `### Flow` and `### How to review` headings, in that order, when their behaviors require them; they come last so the labels above do not render inside their sections. The testing content goes under `## Testing` (or the template's testing heading). When `### Flow` is present, a `---` line with a blank line on each side SHALL come before `### Flow` and after its diagram, so the diagram stands apart from the prose; without `### Flow` there is no `---` line. The agent MUST NOT rename or reorder the labels or headings, add labels such as `Idea:` or `Changes:`, or leave an empty optional label.

#### Scenario: Null-safe helper with a test

- **GIVEN** a repo with no PR template and a branch that makes `add` treat null as 0 and adds `math.test.js`
- **WHEN** the user asks for a PR description
- **THEN** the body has `## Summary` with `Why:`, `How:` and `Risk:` lines, then `## Testing`; it has no `### Flow` or `### How to review` heading

#### Scenario: Repository template present

- **GIVEN** a repo whose `.github/PULL_REQUEST_TEMPLATE.md` has `## Description` and `## Test plan`
- **WHEN** the user asks for a PR description
- **THEN** the labels sit under `## Description` and the testing content under `## Test plan`; no `## Summary` heading is added

### Behavior: Title names the change

When the agent proposes a PR title, it SHALL write the ticket key (when there is one), a colon, then one sentence that starts with a verb and names what changes. In a repository with several components (services, crates, helm charts, packages), the agent SHALL put the scope between the key and the sentence: the names of the changed components, comma-separated (`ABC-123: orders-api: Add request validation`). A component is a part that is built, deployed or released on its own; a folder that groups files for several components is not one. The scope MUST name components, never a team, a grouping folder, or a change type (`payments:`, `infra:`, `feat:`). When no changed file sits in a component's own directory, the title SHALL have no scope; the agent MUST NOT make up a scope name. The agent SHALL decide the scope from these rules, never by copying the scope of older titles or commits.

#### Scenario: Monorepo crate change

- **GIVEN** a monorepo of Rust crates and a branch that changes `metrics-api` and `metrics-common`
- **WHEN** the user asks for a PR title
- **THEN** the title reads `ABC-…: metrics-common, metrics-api: Add …`

#### Scenario: DNS record in a team folder

- **GIVEN** a branch that adds an `alerts-api` DNS record under a `platform/` folder, in a repo whose older titles read `ABC-1: platform: add … DNS`
- **WHEN** the user asks for a PR title
- **THEN** the title starts with the ticket key, names `alerts-api`, starts its sentence with a verb, and has no `platform:` prefix

### Behavior: Why before how (need + intuition first)

Under `Why:` the agent SHALL explain why the change is needed and the intuition behind it, in the system's own names, before any mechanism. A bare statement of the gap ("the RPC returns UNIMPLEMENTED") does not explain the need. When `Why:` holds both the need and the idea, it SHALL be two short paragraphs: the need first, then the idea and its trade-off. When a picture of the idea is shorter than prose (which data is read, what it holds), the second paragraph SHALL end with a small fenced plain-text diagram of it. Product framing ("v4 replaces v2 and v3 with one API") SHALL NOT stand in for the technical contract.

- For a feature: the missing technical contract (the RPC, endpoint, function or field, and what it returns today), what callers need it for, then the idea that makes the approach work and its trade-off, if any. A consequence the gap already makes plain ("clients cannot move to v4 until it serves the RPC") SHALL be left out.
- For a fix: what the code does or fails to guarantee, stated as the precise technical mechanism, followed by the observed impact in a sentence or two as evidence, then the idea of the fix. `Why:` SHALL open with the mechanism, not with an incident narrative or a date.
- For one step toward a larger goal (a migration, cutover or teardown): `Why:` SHALL open with one sentence naming that goal, then state what blocks it and why.
- Team shorthand SHALL be replaced with plain words or defined where first used.

`Why:` MUST NOT be a file list or a description of the implementation.

#### Scenario: Feature that reuses an existing data source

- **GIVEN** a branch that adds a metric listing which reads small per-day index files instead of data files
- **WHEN** the user asks for a PR description
- **THEN** `Why:` names the goal the listing serves, states that clients cannot list a device's metrics before requesting their values and must keep calling the older API, then gives the idea: a listing needs only the distinct metrics, which the small per-day index files already hold, so it stays cheap

#### Scenario: Reliability fix after an outage

- **GIVEN** a branch that adds a missing connect timeout after a deploy caused errors
- **WHEN** the user asks for a PR description
- **THEN** `Why:` opens with the missing timeout and what it makes the code do (a TCP connect blocking until the kernel stops retrying the SYN), gives the outage briefly as evidence, then states the idea: fail the connect fast so the request moves to the other replica

#### Scenario: One step of a teardown

- **GIVEN** a branch that moves a certificate from a legacy app to its replacement so the legacy app can be removed later
- **WHEN** the user asks for a PR description
- **THEN** `Why:` opens with the teardown goal in one sentence, then explains that the replacement still depends on the legacy app for that certificate and what removing the app would break

### Behavior: How is short and grouped by concern

`How:` SHALL open, on the label's line, with one or two sentences that name the main addition by its code name, say what it returns or does, and name the existing behavior or data it builds on ("Adds `MetricsService::list_metrics`, which returns the device's distinct metrics, sorted, in batches. Like the older API, it reads the per-day index files instead of the data files."). Bullets, when used, follow those sentences, never start the section, and do not repeat them. After it the agent SHALL write two to four full sentences or bullets; each bullet starts with a bold lead that names the part it changes as the `### Flow` diagram or the code names it (a step, component or type), never a made-up label, and the bullets follow the order of the request path. They say what changes for callers, grouped by concern (for example validation, storage, API), not by file. Each states a decision a reviewer should judge, readable without the diff. The agent MUST NOT use noun-phrase fragments, list files or commits, or repeat what code comments, values files, the ticket or the `### Flow` diagram already carry. An edge case appears in `How:` only with a concrete example that makes it understandable; otherwise it is left to the diagram or the testing section. When the change is one step of a rollout or migration, the plan SHALL be one of the bullets, including when the new component starts being used. When the diff includes a refactor that exists only to make the change possible, one bullet SHALL say why it was needed and whether it changes behavior.

#### Scenario: Multi-file feature

- **GIVEN** a branch that touches twelve files across a service, a handler and tests
- **WHEN** the user asks for a PR description
- **THEN** `How:` has at most four sentences or bullets, each naming a concern and its decision, and no file inventory

#### Scenario: Constructor added so a new config field does not touch every caller

- **GIVEN** a branch that adds a config field, plus a constructor and a migration of hand-written configs to it
- **WHEN** the user asks for a PR description
- **THEN** one `How:` bullet explains that the field alone would have required editing every hand-written config, that the constructor removes that cost, and that the migration changes no behavior

### Behavior: Component diagram when structure matters

When the change adds, removes or reorders a step on a request's path (a module, service or call to an outside system), even inside one service, the agent SHALL add a `### Flow` heading followed by a plain-text diagram in a fenced `text` code block. The diagram reads top-down along one path, from the entry point to the response, one step per line with its crate or service in parentheses, each step titled with the lead name of the `How:` bullet that covers it, so a reader sees the groups first and maps each bullet to a step; it marks the new or changed part, and shows each decision as a side branch with its outcome (a refusal, an error status, an early return, a retry), with a concrete example where the condition alone is unclear. For a restructuring it can show before and after. When the steps stay the same, such as a new check inside one function, the agent SHALL omit `### Flow`. The agent MUST NOT use Mermaid or another diagram language.

#### Scenario: New planner called from a handler

- **GIVEN** a branch that extracts a pure planner module called from a handler that reads and writes the database
- **WHEN** the user asks for a PR description
- **THEN** a `### Flow` heading is followed by a fenced plain-text diagram that runs top-down handler → planner → database, marks the planner as new, and shows the no-op decision as a branch

#### Scenario: Validation inside one function

- **GIVEN** a branch that only adds an empty-input check inside one function
- **WHEN** the user asks for a PR description
- **THEN** there is no `### Flow` heading

### Behavior: Review guide for larger changes

When the diff changes logic in three or more files, or has several commits with distinct changes, the agent SHALL add a `### How to review` heading with a table of up to three rows and the columns blank, `Where`, `Why`: `1. Start with` (the core of the change and why), `2. Core logic` (the part most likely to be wrong and what could go wrong), and `3. Skim` (mechanical parts and why they are safe). For smaller diffs the agent SHALL omit it.

#### Scenario: Feature plus mechanical refactor

- **GIVEN** a branch with one commit that adds request checks and a query, and one commit that renames a type across many files
- **WHEN** the user asks for a PR description
- **THEN** `### How to review` points to the request checks and query first, names the risky part with its failure mode, and marks the rename commit as safe to skim

### Behavior: Risk is stated explicitly

The agent SHALL write a `Risk:` line that answers, in one or two sentences, whether the change breaks a public API, protocol, config or stored data format (and what callers must change), changes authentication or authorization, migrates data, or depends on a deploy order. When none applies, the line SHALL say so explicitly ("No breaking change; no change to authorization, stored data or deploy order."). The agent MUST NOT omit the line or leave it as a placeholder.

#### Scenario: Renamed response field

- **GIVEN** a branch that renames a public JSON response field from `user_name` to `username`
- **WHEN** the user asks for a PR description
- **THEN** `Risk:` names the renamed field and what clients must change

#### Scenario: Internal-only change

- **GIVEN** a branch that adds a private helper and its unit test
- **WHEN** the user asks for a PR description
- **THEN** `Risk:` states that there is no breaking change and no change to authorization, stored data or deploy order

### Behavior: Testing section substance

The agent SHALL keep the testing section short: which behaviors the tests cover (named by behavior, not "added tests"), where the change was verified, a link to the ticket or PR that holds the evidence, and what was not tested when that matters. It MUST NOT include command output, counts or step lists. For a config-only or deploy PR, the agent SHALL point to the tests and verification of the code being deployed. The agent MUST NOT write a bare "N/A", "tested", or "no testing required".

#### Scenario: Tests already run

- **GIVEN** the branch added a unit test for rejecting empty input
- **WHEN** writing the PR description
- **THEN** the testing section names that behavior and the test file, not a bare "passed"

#### Scenario: Config-only deploy PR

- **GIVEN** a branch that only adds helm values for code merged earlier and verified in staging
- **WHEN** writing the PR description
- **THEN** the testing section is one sentence: covered by unit tests and verified in staging, with the ticket link; no helm output or check lists

### Behavior: Diff-grounded accuracy

The agent SHALL read the **committed** branch changes before drafting: find the merge base against the base branch the user named (else the default branch), list the files changed by those commits, and read enough of the diff to explain the change. The description MUST be grounded in that evidence plus any ticket or issue text. Uncommitted edits are excluded unless the user asked to include work in progress. The agent SHALL deliver the body in one fenced code block whose fence is longer than any fence inside it, so its edges are clear and it copies exactly. When updating an existing description, the agent SHALL first compare each of its sentences with the current diff and report the sentences that no longer hold, then rewrite.

#### Scenario: Only validation fix in the diff

- **GIVEN** the committed branch diff only tightens null checks with no new endpoints
- **WHEN** the user asks for a PR description
- **THEN** the description describes that validation fix and claims no unrelated features or services

#### Scenario: Description went stale after new commits

- **GIVEN** an existing description that says an RPC still returns UNIMPLEMENTED, and later commits that connect it
- **WHEN** the user asks to update the PR description
- **THEN** the agent first reports that sentence as stale, then writes a description that says the RPC is served

## Constraints

### Constraint: Technical wording

The agent MUST NOT describe systems with a person's verbs ("asks", "knows", "wants", "answers", "sees", "lets"), use metaphors, coined labels or vague qualities ("robust", "seamless", "properly"), or use "may" (ambiguous between permission and possibility). It uses standard technical terms, the words the code and API already use, and the operation's own verb: a client sends a request, a service returns rows, stores a value, requires a field, refuses a request. It writes in the active voice with the component, function or change as the subject ("Validates the request", "Skips missing days"). Use "can" for capability or allowance, a noun phrase for limits, or state the exact condition. Sentences are short and natural, one idea each, with plain verb forms ("v4 replaces v2", never "v4 is to replace v2"). No conversational phrasing ("whatever its timestamp", "however many"), temporary status filler ("for now"), or unguaranteed claims ("always set"); state the exact condition ("even when its rows fall outside the time range").

### Constraint: Only what a reviewer needs

The agent MUST NOT write corporate filler, "please review" checklists, or detail that does not help a reviewer judge the change: file or env-var inventories, commit-by-commit lists, raw metric dumps, reproduction commands, line counts. When a ticket or commit already holds such detail, the agent points to it.

### Constraint: No invented validation

The agent MUST NOT claim features, files, tests, deploys, or manual checks that the diff, the session, or the user do not support.

### Constraint: Do not implement as the PR description task

The agent MUST NOT treat a PR-description request as permission to implement product changes; the description is the deliverable unless the user also asks to code.

<!-- skillet-version: 1.8.0 -->
