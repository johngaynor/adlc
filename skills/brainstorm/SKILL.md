---
name: brainstorm
description: Use when starting a new piece of work from a rough idea at any altitude — the user wants to kick off an ADLC task, or doesn't yet know whether the idea is an initiative, project, milestone, or issue. Runs a collaborative dialogue to sharpen the idea, classifies which level of the hierarchy it belongs at, then lands it there — an issue-sized draft is handed to /adlc:issue for creation; an idea above issue level becomes a metadata-only shell handed to its construct skill.
---

# Brainstorm

Sharpen a rough idea into a crisp problem statement, classify which level of
the hierarchy it belongs at, and land it there — the front door of the ADLC
lifecycle (`brainstorm → spec → plan → execute → pr`, see
[`METHODOLOGY.md`](../../METHODOLOGY.md)). Ideas don't arrive pre-sized: what
sounds like a task may be a whole initiative, and vice versa. The dialogue runs
first, then the idea is classified per the hierarchy in
[`reference/pm-seam.md`](../../reference/pm-seam.md) § Hierarchy. An
issue-sized idea's approved draft is handed to
[`/adlc:issue`](../issue/SKILL.md) — the single owner of issue creation — to
create or retrofit the task's card; this remains the only lifecycle stage that
can run before the card exists, and the division of labor holds: this stage
owns the sharpening dialogue, `/adlc:issue` the metadata questions (parent
project, milestone, labels) and the write. An idea above issue level becomes a
metadata-only **shell** (the pattern pinned by
[`/adlc:breakdown-initiative`](../breakdown-initiative/SKILL.md)) handed to its
construct's own skill to flesh out.

## Arguments

- `taskRef` (optional) — an existing issue URL or identifier to brainstorm
  against. When given, this run is a **retrofit**: the card already exists (in any
  shape — an old-format `## Idea` card, a bare stub, someone's freehand notes) and
  this stage will replace its description with the summary artifact, preserving
  the old content. A retrofit pins the level to issue — the construct already
  exists as a card — so step 2's classification is skipped. When omitted, this
  run **creates** the construct the classification lands on.

## Workflow

1. **Dialogue with the user.** Ask one question at a time to clarify purpose,
   constraints, and success criteria. Do not invent scope the user hasn't stated —
   if something is unclear, ask rather than assume. On a retrofit, read the
   existing card first (`readTask` per
   [`reference/pm-seam.md`](../../reference/pm-seam.md)) and treat its content as
   input to the dialogue.
2. **Classify the altitude.** Once the dialogue has converged, apply the
   decision test in `reference/pm-seam.md` § Hierarchy to what it surfaced and
   present the four levels as a single-select prompt (use the AskUserQuestion
   tool; fall back to a plain-text numbered question if unavailable): your
   recommendation first, marked "(Recommended)", each option carrying its
   one-line Hierarchy definition. The user's choice is binding — the level is
   never inferred silently. Two caveats:
   - **Milestone** needs a home: resolve the target project first (one the user
     names, else `.adlc/config.json`'s `pm.project` default). When none
     resolves, don't offer milestone — recommend project level instead.
   - Classification happens after the dialogue, not before — sizing an idea is
     only reliable once its scope has been talked through.
3. **Draft the deliverable** for the chosen level:
   - **Issue** — a concise title plus the summary artifact per the seam's
     Card Data Model:
     - **Brief description** — 1–2 sentences, no heading, that stand alone as
       the task description at a glance.
     - **Collapsed Notes** — a `>>> ### Notes` block of key-finding bullets
       carrying the problem, the motivation/why-now, and success criteria
       sharply enough that a fresh session could spec from the card alone.

     Solution design and implementation detail do **not** belong here — that is
     spec/plan territory.
   - **Initiative / project / milestone** — a **shell**: the construct's
     metadata layer only, the frontmatter fields of its template
     ([`initiative`](../initiative/template.md) — name, `summary`, `status`,
     `targetDate`; [`project`](../project/template.md) — name, `summary`,
     `state`, `targetDate`, plus the initiative link, offered from
     `listInitiatives()` and skippable; [`milestone`](../milestone/template.md)
     — the step 2 project, name, `targetDate`, and its 1–3 sentence exit
     criteria if the dialogue already produced them). Shell names follow the
     seam's § Hierarchy Naming: a project shell linked to an initiative takes
     its `<Ref>: ` shorthand prefix, and a milestone shell takes the next
     `M<n>:` in its project's checkpoint order. No description depth —
     the Notes block, PRD content, and solution design belong to the
     construct's own skill, not the shell.
4. **Confirm with the user.** Present the draft — title and artifact, or shell
   fields — and get explicit approval. This one gate happens **before**
   anything is created or overwritten — never touch the PM or a file on a
   draft the user hasn't seen.
5. **Create the approved deliverable.**
   - **Issue** — delegate the write to [`/adlc:issue`](../issue/SKILL.md),
     threading the approved title and artifact, this run's `taskRef` when it
     is a retrofit, and any parent (project or milestone) the dialogue
     happened to surface. That skill owns everything from here: the metadata
     questions its template requires, the `createTask` call per
     `reference/pm-seam.md` (status `Backlog` on create; old content
     preserved into Notes on a retrofit), the URL report, and the hand-off to
     the workflow bridge with `completedStage: brainstorm`. This stage makes
     no PM write and no bridge call of its own — the threaded,
     already-approved draft satisfies `/adlc:issue`'s approval gate, which
     re-prompts only if its metadata dialogue changes the draft.
   - **Shell, Linear configured** — pre-flight for a same-name hit first
     (`listInitiatives` / `listMilestones` per `reference/pm-seam.md`; the
     provider's native project listing, per the seam's discipline clause) — a
     hit becomes a question (flesh that one out instead, or rename), never a
     duplicate. Then call the level's save operation — `saveInitiative`,
     `saveProject`, or `saveMilestone` — with the approved card fields and a
     pending-marker description naming the flesh-out skill:
     `PRD pending — run /adlc:project <name>` for a project,
     `Description pending — run /adlc:initiative <name>` for an initiative,
     `Exit criteria pending — run /adlc:milestone <name>` for a milestone
     whose criteria didn't emerge in dialogue. Card-field values live in the
     fields, never pasted into the description.
   - **Shell, no PM configured** — write a template-shaped stub to
     `.ai/product/<level>s/<kebab-slug>.md` (slug from the name; directories
     created as needed): the frontmatter filled with the approved fields, the
     `# <Name>` H1, and the same pending-marker as the body — exactly as
     `/adlc:breakdown-initiative` writes project shells. The **issue** path
     needs no such branch here — its no-PM fallback belongs to
     `/adlc:issue`, which writes the draft under `.ai/product/issues/`.
6. **Report and hand off.**
   - **Issue** — nothing further: the URL report and the workflow-bridge
     hand-off ([`/adlc:next`](../next/SKILL.md) with
     `completedStage: brainstorm`) ride with the `/adlc:issue` delegation in
     step 5 — the bridge owns the lifecycle order and what comes next.
   - **Shell** — give the user the URL (or file path), then prompt (use the
     AskUserQuestion tool; fall back to a plain-text question if unavailable):
     - **Flesh out now** — invoke the construct's skill in this same session,
       threading the ref (`/adlc:initiative` by exact name,
       `/adlc:project <projectRef>`, `/adlc:milestone <project> <name>`) so
       its retrofit path picks up the shell while the dialogue's thinking is
       still in session context.
     - **Stop here** — end cleanly; the shell stands and its construct skill
       fleshes it out whenever its turn comes.

     Shells never enter the lifecycle — the `/adlc:next` bridge is issue-only.

## Boundaries

- **Never** create or overwrite anything before the user has approved both the
  classification and the draft — the step 4 gate always comes first.
- **Never** infer the level silently — classification is the user's explicit
  choice at step 2, every time.
- **Never** write description depth onto a shell — no Notes block, no PRD
  content, no solution design; shells are metadata-pure and their depth belongs
  to the construct's own skill.
- **Never** discard an existing card's content on a retrofit — it survives inside
  the Notes dropdown.
- **Never** write code, create a branch, or touch the task's worktree here — that
  starts at `/adlc:execute`.
- **Never** call `createTask` directly from this stage — creation is
  `/adlc:issue`'s surface; this stage's output is the approved draft it
  threads through.
- **Ask First** before broadening scope beyond what the user described.

## Done when

Either the approved draft has been handed to `/adlc:issue` and, through it, a
`Backlog` card exists (created, or retrofitted in place) whose description is
the summary artifact — a brief 1–2 sentence description plus a collapsed
`### Notes` block — with its metadata set and the user holding its URL; or
the approved shell exists at the classified level — card fields filled,
pending-marker description, in the PM or as its `.ai/product/` stub — with
its URL or path reported and the flesh-out prompt resolved: the construct's
skill invoked, or Stop here chosen.
