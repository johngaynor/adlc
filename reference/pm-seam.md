# The PM Seam

Every ADLC lifecycle skill (`brainstorm`, `spec`, `plan`, `execute`, `pr`) and
planning-layer skill (`initiative`, `project`, `milestone`)
talks to the project-management system through this seam and nothing else — no skill
calls the PM ad hoc. The seam has exactly one implementation — **Linear**
(`"provider": "linear"`), connected per repo at `/adlc:init` and recorded as
`pm.provider` in `.adlc/config.json`. One Linear issue is the whole record for a
task, and its description is the canonical living document.

Skills speak in the operations and the canonical card layout below; the
concrete Linear MCP calls live in [Provider Mapping](#provider-mapping). Because
Linear is the seam's only backend, skills may also lean on Linear-native
constructs directly — `>>>` collapsibles, workflow states, milestones, branch
auto-linking — where a step needs them: the seam is an architectural discipline
(one PM touchpoint), not a lowest-common-denominator abstraction. If a second PM
ever becomes necessary, it would arrive as a new mapping behind these same
operations.

**No provider configured:** a stage whose preconditions require the PM (see
[Preconditions Contract](#preconditions-contract)) first verifies that
`.adlc/config.json` has a `pm` block with `"provider": "linear"` — any other
provider value is treated the same as no PM at all. If the check fails, the
stage refuses with: "No PM provider is configured for this repo — run
`/adlc:init` to connect one." Setup lives in exactly one place (`init`); no
other skill carries an inline setup flow.

## Hierarchy

Work lives at exactly one of four levels. These definitions are the seam's
shared vocabulary — planning-layer skills apply them as a sizing gate, and no
skill redefines them inline:

- **Initiative** — an outcome-phrased strategic goal served by several
  projects. Contains projects only, never issues. Its content is why + success
  criteria + health updates — no solution design. `/adlc:initiative` owns this
  level; the seam can create, read, and update initiatives (`saveInitiative`)
  and attach projects to them.
- **Project** — one shippable chunk of work with a clear outcome and an end.
  Contains issues, documents, and milestones, and is designed to complete —
  progress graphs and predicted completion assume it. The **PRD** lives here:
  in the project description, with heavier supporting material as project
  documents. `/adlc:project` owns this level.
- **Milestone** — an ordered checkpoint inside one project, grouping a subset
  of its issues. Project-scoped — a milestone never spans projects.
- **Issue** — one task-sized change: the lifecycle card whose description is
  the canonical living document (see [Card Data Model](#card-data-model)).

The decision test, applied top-down:

- Needs **more than one shippable chunk** → initiative; exactly one → project.
- Has a **deliverable and an end** → project; a domain that never completes
  ("training", "billing") → a label, not a project.
- A **phase within one chunk** → milestone; something that spans chunks →
  initiative or label (milestones can't span projects).
- **One agent can spec → plan → PR it** → issue; anything that outgrows that →
  split it, or promote it a level.

### Naming

Milestone and project names carry their upstream context, so a name quoted
outside its parent — in a search result, a flat list, a status update — still
reveals where it sits. Skills that name these constructs follow this rule and
never restate it:

- **Milestones** are named `M<n>: <Name>`, `n` sequential in checkpoint order
  within the project, counting existing checkpoints — a project with two
  checkpoints gets `M3:` next. When a new checkpoint belongs mid-sequence in a
  project whose milestones are already numbered, the creating skill surfaces
  the conflict and asks per case — take the next creation-order number, or
  renumber the siblings; never an automatic renumber.
- **Initiative-attached projects** are named `<Ref>: <Name>`, where `<Ref>` is
  a 1–3 word shorthand for the initiative, agreed in dialogue and reused
  across sibling projects — derive it from already-attached siblings' names
  before inventing one. Projects with no initiative stay freeform.

## Dependencies

Issues can depend on each other: a **dependency** is a directional blocking
relation — the *blocker* blocks the *blocked* — declared through
`linkDependency` and read through `readRelations` (see
[Operations](#operations)). An **open blocker** is a blocking issue whose
status is not `Done`. Dependencies exist at the issue tier only — projects
and milestones have no seam-level dependency construct.

Three rules govern how skills use them:

- **Declare, don't restate.** A dependency lives as the PM relation, never
  duplicated as card prose — the relation is the single source of truth for
  what a task is waiting on.
- **Gate on open blockers.** A stage about to invest work in a task (`plan`,
  `execute`) reads its relations first and, when open blockers exist,
  surfaces them and gets explicit confirmation before proceeding — never a
  hard refusal, never a silent pass. A stale relation is the user's call to
  override here and remove in the provider's UI.
- **Chain ordered sets.** A skill that files a set of issues in a deliberate
  order (today `/adlc:breakdown-milestone`) offers, at its batch approval
  gate, to chain each issue to its predecessor — ordered does not always
  mean dependent, so the chain is proposed, never forced.

## Operations

Nineteen operations make up the seam — eleven at the issue tier, then eight at the
planning tier (projects, milestones, and initiatives). Each is documented below with its
signature and semantics; the concrete Linear MCP actions are tabulated under
[Provider Mapping](#provider-mapping).

### `createTask(taskRef?, title, summaryMarkdown, project?, milestone?, labels?, status?) → taskRef`

Create-or-retrofit. With no `taskRef`: creates a new issue with the given
title, status `Backlog` (or the given `status`), and description seeded with the
summary artifact — the
brief 1–2 sentence preamble plus its collapsed `>>> ### Notes` block (see
[Card Data Model](#card-data-model)). With a `taskRef` (an existing card):
replaces the description with that same layout, carrying
the old description's content into the Notes dropdown so nothing is lost, and
updates any metadata fields given. The optional metadata is the issue's card
layer, per the tier's template (`skills/issue/template.md`): `project` (the
parent project — the standard path; an unattached issue is the exception),
`milestone` (a checkpoint within that `project` — never passed without it),
and `labels` (applied under the mapping's append-before-write rule: on a
retrofit the existing set is read and appended to, never replaced). Returns
the `taskRef` (the issue identifier/URL) for the caller to hold in session context.

### `writeSection(taskRef, sectionName, markdown)`

Idempotent upsert of one artifact block in the issue's description. If the block
already exists, its content is replaced in place; if not, it is appended. Re-running
a stage never duplicates a block. Block boundaries per artifact (layout under
[Card Data Model](#card-data-model)):

- `Summary` — from the start of the description to the first `---` divider (the
  untitled preamble plus its collapsed Notes block).
- `Specification` / `Technical plan` / `Progress` / `Outcome` — from the `---`
  divider immediately before the block's `# <name>` heading to the divider
  immediately before the next `# <name>` heading or, if none, the end of the
  description. A divider *inside* a block (like the one an older card may still
  carry before the spec's Risks & unknowns dropdown) belongs to that block —
  boundaries are the dividers that directly precede an H1 heading.

A card still carrying legacy `## <name>` sections from before this layout is
migrated on touch: the first stage that would write one of these blocks rewrites
the legacy section into its H1-after-divider form.

### `readTask(taskRef) → { sections: {name→markdown}, checklist: [{text, done}], status, project? }`

Reads the issue and parses its description into a map of artifact name → markdown
body using the block boundaries defined under `writeSection` — the untitled preamble
parses as `Summary`, each `# <name>` block under its own name — plus the
`# Progress` checklist as a list of `{text, done}` entries, and the issue's current
status. `project` is the issue's project reference when it belongs to one —
the provider's issue read already carries it (see
[Provider Mapping](#provider-mapping)), so this is surfaced, not fetched. This
is how every stage determines its precondition before acting, and how the code
stages reach the project for [Delivery Resolution](#delivery-resolution).

### `tickPhase(taskRef, phaseText, done=true)`

Sets one checkbox in the `# Progress` block — the one whose text matches
`phaseText` — to checked (or unchecked, if `done=false`). Leaves every other line in
the section untouched.

### `applyLabel(taskRef, labelName)`

Idempotently ensures a label named `labelName` exists and is applied to the issue.
If the label does not exist in the backend, it is created first (default color).
Applying a label the issue already has is a no-op — a stage that re-runs never
duplicates a label or errors. Linear's label update replaces the issue's full
label set, so the mapping's append-before-write rule is mandatory (see
[Provider Mapping](#provider-mapping)).

### `setStatus(taskRef, status)`

Sets the issue's workflow state to one of the exact status values (see
[Status Mapping](#status-mapping)).

### `closeTask(taskRef)`

Sets the issue's status to `Done`. Equivalent to `setStatus(taskRef, "Done")`, named
separately because it is the lifecycle's terminal call — made by the post-merge
poller `pr` spawns when the PR merges, and by `/adlc:cleanup` as the safety net.

### `findTasks(filter) → taskRef[]`

Queries the PM for issues matching `filter` — for example, "has `# Specification`, no
`# Technical plan`" — so a stage can offer a resume candidate when the caller has no `taskRef`
in hand. "Brainstormed but not specced" means a non-empty description with no
`# Specification` heading; where the provider's search cannot express a filter
reliably, fall back to label presence (`spec`, `plan`) as the signal.

### `resolveCurrentTask() → taskRef`

Resolves the task for the current agent without a shared pointer. Pre-code stages
(`brainstorm`, `spec`, `plan`) use the `taskRef` already held in the agent's session
context. Code stages (`execute`, `pr`) parse the current git branch
(`<initials>/<issue-identifier>-<slug>`), extract the issue identifier, and look up the
issue. See [Task Identity Resolution](#task-identity-resolution).

### `linkDependency(blockerRef, blockedRef)`

Declares one dependency per [Dependencies](#dependencies): the issue at
`blockerRef` blocks the issue at `blockedRef`. The relation is written in one
canonical direction — on the blocked side — append-only and idempotent, so
re-declaring an existing dependency never duplicates it or disturbs the
issue's other relations. Removal has no seam operation: a stale relation is
removed in the provider's own UI.

### `readRelations(taskRef) → { blockedBy: [{taskRef, title, status}], blocks: [{taskRef, title, status}] }`

Reads the issue's blocking relations in both directions, each related issue
carrying enough state to apply the open-blocker rule: `blockedBy` entries
whose status is not `Done` are the task's open blockers; `blocks` entries are
the issues waiting on it — what `pr`'s post-merge poller reports as newly
unblocked once the task closes.

### `saveProject(projectRef?, name, prdMarkdown, initiative?, summary?, targetDate?, state?, links?) → projectRef`

Create-or-retrofit, mirroring `createTask` one level up the
[Hierarchy](#hierarchy). With no `projectRef`: creates a project on the
configured team with the given name and the PRD as its description, attached to
`initiative` when one is given, plus the optional card fields — `summary` (the
project card's short summary, max 255 chars), `targetDate`, `state` (a project
status — `Backlog` / `Planned` / `In Progress` / `Paused` / `Completed` /
`Canceled` by default; a workspace's renamed state maps by position), and
`links` (external link attachments, each `{url, title}`). With a `projectRef`:
replaces that project's
description with the approved PRD, updates any card fields given, and attaches
the initiative if given. The PRD
always lives in the description — never only in a document. Returns the
`projectRef` (project URL or identifier) for the caller to hold in session
context; like `taskRef`, it is never persisted to a shared pointer file.

### `readProject(projectRef) → { name, description, initiative, summary, state, targetDate, resources }`

Reads a project — its name, description (the PRD, or whatever freehand content
predates one), initiative membership (empty if unattached), the card fields
(`summary`, `state`, `targetDate`), and `resources`: the attached documents and
external links as `{ title, url }` entries (document content is read on demand,
not inlined). This is how `/adlc:project` decides between retrofit input and a
linkage prompt, and how a retrofit sees a shell's breakdown-set metadata
instead of re-deriving it.

### `attachProjectDoc(projectRef, title, markdown)`

Creates a document on the project. Used only for supporting material too heavy
for the description — the PRD itself stays in the description per
`saveProject`.

### `saveMilestone(projectRef, milestoneRef?, name, targetDate?, description?) → milestoneRef`

Create-or-retrofit, mirroring `saveProject` one level down the
[Hierarchy](#hierarchy). With no `milestoneRef`: creates a milestone — an
ordered checkpoint per [Hierarchy](#hierarchy) — in the given project, with an
optional target date and an optional phase-level description; the new milestone
lands at the provider's default position (the end of the checkpoint order — the
seam exposes no reordering). With a `milestoneRef`: updates that milestone's
fields in place. Callers pre-flight with `listMilestones` so a same-name hit
becomes a question — retrofit it, or rename — never an accidental duplicate.
Returns the `milestoneRef` (milestone ID) — the human-facing URL is constructed
per [Provider Mapping](#provider-mapping).

### `listMilestones(projectRef) → [{ milestoneRef, name, targetDate, description }]`

Lists the project's milestones in checkpoint order — the pre-flight for
`saveMilestone` (same-name dedupe, and showing where a new checkpoint would
land) and the lookup for anything that files issues into milestones.

### `saveInitiative(initiativeRef?, name, description, summary?, targetDate?, status?) → initiativeRef`

Create-or-retrofit, mirroring `saveProject` one level up the
[Hierarchy](#hierarchy). With no `initiativeRef`: creates the initiative with
the given name and the full-context description, plus the optional card
fields — `summary` (the short description shown on the initiative card, max
255 chars), `targetDate`, and `status` (one of `Proposed` / `Planned` /
`Active` / `Completed` / `Canceled`). With an `initiativeRef`: updates that
initiative's fields in place. Callers pre-flight with `listInitiatives` so a
same-name hit becomes a question, not a duplicate. Returns the
`initiativeRef` for the caller to hold in session context.

### `listInitiatives() → [{ initiativeRef, name, summary, status, targetDate }]`

Lists the workspace's initiatives — for a dialogue's "which initiative does
this serve?" question, and the same-name pre-flight before `saveInitiative`
creates one.

### `readInitiative(initiativeRef) → { name, summary, description, status, targetDate, resources }`

Reads one initiative's content — its outcome statement and success criteria —
as context for downstream dialogue, plus `resources`: the initiative's attached
documents as `{ title, url }` entries (document content is read on demand, not
inlined).

## Card Data Model

One issue is the whole record for one task. Its description is a markdown
document that accumulates one artifact per lifecycle stage, every artifact in the
same glanceable layout — brief prose visible, detail tucked into collapsible
sections, blocks separated by `---` dividers, one H1 heading per block after
the untitled preamble. The layout is written in Linear-flavored markdown
(`>>>` collapsibles), which Linear renders natively:

```
Title:  <feature name>
Status: Backlog → Todo → In Progress → In Review → Done

Description:
  <brief 1–2 sentence task description>  ← issue (untitled preamble)
  >>> ### Notes … >>>                    ← issue (collapsed key findings)
  ---
  # Specification                        ← spec: summary paragraph ending in a verdict…
  >>> ### Approach … >>>                 ← …then its three fixed collapsibles
  >>> ### Blast radius … >>>
  >>> ### Test & coverage … >>>
  >>> ### Risks & unknowns … >>>         ← spec (blockers resolved before plan)
  ---
  # Technical plan                       ← plan: ordering rationale…
  >>> ### Phase 1 … >>>                  ← …then one collapsible per phase
  >>> ### Phase 2 … >>>
  ---
  # Progress                             ← written by plan (checklist), ticked by execute
  ---
  # Outcome                              ← written when a task closes without a code PR (optional)
```

The canonical artifacts, exact and case-sensitive where named, are:

- **`Summary`** — the untitled preamble: 1–2 sentences that stand alone as a task
  description at a glance, plus a collapsed `>>> ### Notes` block whose bullets carry
  problem, motivation, and success criteria sharply enough that a fresh session could
  spec from the card alone.
- **`Specification`** — the `# Specification` H1 block: a small summary paragraph of
  what the spec discovered, the fixed collapsibles `### Approach`,
  `### Blast radius`, and `### Test & coverage`, then a collapsed
  `>>> ### Risks & unknowns` block (see [Artifact skeletons](#artifact-skeletons)).
  Anything listed there as a blocker must be resolved before the technical plan.
- **`Technical plan`** — the `# Technical plan` H1 block: the phased plan written by
  `plan`.
- **`Progress`** — the `# Progress` H1 block: the phase checklist written by `plan`
  and ticked by `execute`.
- **`Outcome`** — the `# Outcome` H1 block, optional: written when a task closes
  without a code PR.

No skill invents an artifact outside this list.

`# Progress` holds a markdown checklist, one `- [ ] Phase <n>: <name>` line per
plan phase, its text matching the phase heading in `# Technical plan` exactly
(minus the `###`) — that text is `tickPhase`'s lookup key. `execute` flips boxes
to `- [x]` as phases complete via `tickPhase`. Phases live as a checklist inside
the issue rather than as sub-issues, to keep the whole task in one place.

`writeSection` upserts by the per-artifact block boundaries listed with the
operation above: it replaces its own artifact's block cleanly and leaves every other
block untouched. A stage that re-runs never duplicates its artifact or disturbs a
neighboring one.

Labels mirror artifact presence on the issue's card. `spec` and `plan` are the only
canonical labels — applied by their namesake stages via `applyLabel` the moment
their artifact lands (`# Specification` and `# Technical plan` + `# Progress`
respectively; the label keeps the name `plan` even though its section is titled
`# Technical plan`). They accumulate and are never removed: a rewritten spec keeps its `spec` label,
because the artifact still exists. As with section names, no skill invents a label
outside this list.

### Artifact skeletons

The `# Specification`, `# Technical plan`, and `# Progress` blocks each have
exactly one canonical skeleton, pinned here and nowhere else. A stage writing one
of these blocks reproduces its skeleton verbatim — same headings, same
collapsibles, same order — varying only content depth with the task. A section
with nothing to say states `None.`; it is never omitted, so any two cards are
structurally identical.

Two content rules, taken from the
[Linear Method](https://linear.app/method/write-issues-not-user-stories)'s
issue-writing lens, govern both artifacts:

- **Engineering-only.** A card is a plain-language engineering task with a
  clear, defined outcome. Product rationale and product decisions never appear
  in these blocks — they live upstream at the project/milestone. A product
  question surfaced mid-stage goes to `Risks & unknowns` and escalates; it is
  not settled on the card. The brainstorm preamble's 1–2 sentences remain the
  card's only "why".
- **Brevity.** Minimal necessary context; link out to deeper discussion
  instead of inlining it.

`# Specification` skeleton (written by `spec`):

```markdown
# Specification

<summary paragraph — reads standalone, absorbs the problem/goal, ends with an
explicit verdict: **Verdict: ready to plan.** or **Verdict: blocked on <X>.**>

>>> ### Approach

<decisions stated as decisions — "we will X"; real alternatives with honest
rejection reasons>

>>>

>>> ### Blast radius

<named files, modules, and contracts touched — plus what is deliberately
untouched>

>>>

>>> ### Test & coverage

<commitments execute can verify mechanically — named checks or commands>

>>>

>>> ### Risks & unknowns

<risks with mitigations; blockers flagged explicitly; `None.` if empty>

>>>
```

`# Technical plan` and `# Progress` skeletons (written by `plan`, ticked by
`execute`):

```markdown
# Technical plan

<one or two sentences on the phase ordering rationale>

>>> ### Phase 1: <name>

<plain-language prose/bullets of what changes>

**Verify:** <the mechanical check that proves this phase>

>>>

>>> ### Phase 2: <name>

…

>>>

---

# Progress

- [ ] Phase 1: <name>
- [ ] Phase 2: <name>
```

Every phase ends with its `**Verify:**` line inside its own collapsible, and
every `# Progress` line matches its `### Phase <n>: <name>` heading text
exactly (minus the `###`) — that exact match is `tickPhase`'s contract.

## Status Mapping

The exact status values, in lifecycle order:

```
Backlog → Todo → In Progress → In Review → Done
```

| Status | Set by |
|---|---|
| `Backlog` | `issue` — set at issue creation (`createTask`) |
| `Todo` | `plan` — once `# Technical plan` and `# Progress` are written |
| `In Progress` | `execute` — once the task branch/worktree is created |
| `In Review` | `pr` — once the PR is open |
| `Done` | the post-merge poller `pr` spawns — once the PR merges (`closeTask`); `/adlc:cleanup` is the safety net |

`spec` does not change status; the issue stays `Backlog` while it gathers a
specification. Status is a stakeholder-visible progress signal as much as it is task
state — never skip a value or set one out of order. These five names are the seam's
canonical vocabulary; each is a real Linear workflow state (teams that renamed a
state map by position in the lifecycle order — see
[Provider Mapping](#provider-mapping)).

## Task Identity Resolution

Identity is per-agent and derived — there is no shared mutable "current task" pointer
anywhere in the repo, so parallel agents cannot collide.

- **Pre-code stages (`brainstorm`, `spec`, `plan`):** no branch exists yet, because no
  code has changed. The task's identity is the `taskRef` held in the invoking
  agent's own session context — returned by `createTask` in `issue` and threaded
  forward. Cross-session resume (a different agent, or the same agent later) works by
  calling `findTasks` with a filter like "has `# Specification`, no `# Technical plan`", or by
  the user pasting the issue URL. There is no pointer file to read.
- **Code stages (`execute`, `pr`):** `execute` creates a git branch named
  `<initials>/<issue-identifier>-<slug>` in its own git worktree the moment code
  changes begin. The `<issue-identifier>` is the Linear issue identifier,
  lowercase (e.g. `jg/eng-142-linear-lifecycle`). From that
  point the branch is the per-agent task pointer: `resolveCurrentTask` parses the
  current branch name, extracts `<issue-identifier>`, and resolves it to the issue.
  This branch format is also what lets Linear auto-link the eventual PR back to
  the issue.
- **No shared pointer file, ever.** Any local cache a stage keeps for its own
  convenience (for example, a resolved `taskRef` written to disk to avoid re-parsing)
  is worktree-local and listed in that worktree's gitignore — it is never committed and
  never read by another agent.

## Delivery Resolution

How a code stage (`execute`, `pr`) picks the git **base branch** — the branch
the task branch is cut from, and the branch its PR merges into — from the
task's project. This is the single pinned rule; the stages reference it and
never restate it:

1. `readTask(taskRef).project` — no project → the repo's default branch.
2. `readProject(project)` — the PRD's `## Delivery` section (its shape is
   pinned in `skills/project/template.md`) — no section, or an unreadable
   PRD → the default branch.
3. The section's `**Mode:**` line decides: `feature branch` → the base is the
   branch named on its `**Branch:**` line; `everyone` and `gated` → the
   default branch (gating is a runtime concern, not a git one).

Resolution is best-effort and never blocks a stage — any failure along the
chain falls back to the default branch, so projects without a `## Delivery`
section keep today's behavior. The named feature branch is the project's
integration line: every issue under the project builds on and merges into it.
Merging that branch to the default branch when the project completes is
outside the issue lifecycle's scope.

## Preconditions Contract

Each stage reads the issue via `readTask` before acting and refuses to proceed if its
required section(s) are missing, so the lifecycle cannot be run out of order — with
one deliberate exception: `pr` is PM-optional. It must also work as a generic PR
opener with no PM configured at all, so it never hard-refuses on a missing
precondition. Instead, when a task *does* resolve, it treats `# Progress` as a
best-effort check: it warns and asks for confirmation if any box is unchecked,
rather than refusing outright — see `skills/pr/SKILL.md`.

Every stage below except `pr` also requires a configured provider — the `pm` block
check from the intro — and refuses with the standard message when it is absent
(for `brainstorm`, the requirement applies to its issue path — see its row).

| Stage | Requires (must already exist) |
|---|---|
| `brainstorm` | Nothing on the card — this is the foundation stage; it hands the approved draft to `/adlc:issue`, which creates the card, or creates the shell when classification lands above issue level. The configured-provider requirement applies to the issue path (`createTask`); above-issue shells fall back to template-shaped stubs under `.ai/product/`, matching the planning-layer skills. |
| `spec` | The summary artifact — a non-empty description with no `# Specification` heading yet. |
| `plan` | `# Specification`. |
| `execute` | `# Technical plan` and `# Progress`. |
| `pr` | PM-optional / best-effort: if a task resolves, warns (does not refuse) when any `# Progress` box is unchecked; if no task resolves, no precondition at all. |

## Provider Mapping

`/adlc:init` writes the connection details to `.adlc/config.json`. A skill reads
them once per run and follows the mapping below; nothing outside this section
may name a concrete PM API.

### Linear (`"provider": "linear"`)

Config shape (all values verified live at init):

```json
{
  "pm": {
    "provider": "linear",
    "team": "<team key>",
    "teamName": "<team name>",
    "project": "<project id>",
    "projectName": "<project name>"
  }
}
```

- **Transport:** the Linear MCP server.
- **`taskRef`:** the Linear issue identifier (e.g. `ENG-142`) or issue URL.
- **`projectRef` / `initiativeRef`:** the Linear project / initiative ID, slug,
  or URL.
- **Milestone URLs:** the API exposes no URL field on milestones — report
  `<project-url>/milestone/<milestoneRef>` built from the project's URL.
- **Card rendering:** the canonical layout verbatim — Linear renders `>>>`
  collapsibles natively.
- **Statuses:** real workflow states; `setStatus` updates the issue state to the
  canonical name. (Workspaces whose team renamed a state map by position in the
  lifecycle order, e.g. a team's "Ready for Dev" standing in for `Todo`.)
- **PR linking:** the task branch format is what lets Linear auto-link the PR to
  the issue; no PR-body reference is needed.

| Operation | Linear MCP action(s) |
|---|---|
| `createTask` | create issue (`project`, `milestone`, `labels`, `state` params carry the metadata), or read issue → update issue description/fields — on update, `labels` replaces the full set, so read-and-append first |
| `writeSection` | update issue description |
| `readTask` | read issue — the response's project field fills the returned `project` |
| `tickPhase` | update description checkbox |
| `applyLabel` | list team labels → create team label (only if missing) → update issue labels to the **current set plus the new label**. The append-before-write is mandatory: Linear's label update replaces the issue's full label set, so writing only the new label would silently strip every label already on the issue. |
| `setStatus` | update issue state |
| `closeTask` | set state `Done` |
| `findTasks` | search issues |
| `resolveCurrentTask` | parse branch → look up issue by identifier |
| `linkDependency` | update the **blocked** issue with the blocker appended via the `blockedBy` param — append-only at the provider, so re-declares are naturally idempotent |
| `readRelations` | get issue with `includeRelations: true`; when a relation entry omits the related issue's state, follow up with a per-relation issue read (bounded — cards carry few relations) |
| `saveProject` | create project (team from config), or update project fields/description; initiative attach via the project's initiative fields — **never pass the update `id` parameter on create**: it accepts a project *name*, so an accidental pass turns create into a silent update |
| `readProject` | get project with resources included (documents, links, attachments); document content on demand via get document |
| `attachProjectDoc` | create project document |
| `saveMilestone` | create milestone, or update milestone fields — **never pass the update `id` parameter on create**: it accepts a milestone *name*, so an accidental pass turns create into a silent update; on retrofit pass the milestone **ID**, never its name |
| `listMilestones` | list project milestones |
| `saveInitiative` | create initiative, or update initiative fields/description — **never pass the update `id` parameter on create**: it accepts an initiative *name*, so an accidental pass turns create into a silent update |
| `listInitiatives` | list initiatives |
| `readInitiative` | get initiative + list documents filtered by the initiative; document content on demand via get document |
