---
name: brainstorm
description: Use when starting a new piece of work from a rough idea — the user wants to kick off an ADLC task. Runs a collaborative dialogue to sharpen the idea, then hands the approved draft to /adlc:issue, which creates (or retrofits) the task's card in the configured PM.
---

# Brainstorm

Sharpen a rough idea into a crisp problem statement, then hand the approved
draft to [`/adlc:issue`](../issue/SKILL.md) — the single owner of issue
creation — to create or retrofit the task's card. This is the first stage of
the ADLC lifecycle (`brainstorm → spec → plan → execute → pr`, see
[`METHODOLOGY.md`](../../METHODOLOGY.md)), and the only one that can run
before the task's card exists; every later stage assumes one. The division of
labor: this stage owns the sharpening dialogue; `/adlc:issue` owns the
metadata questions (parent project, milestone, labels) and the write.

## Arguments

- `taskRef` (optional) — an existing issue URL or identifier to brainstorm
  against. When given, this run is a **retrofit**: the card already exists (in any
  shape — an old-format `## Idea` card, a bare stub, someone's freehand notes) and
  this stage will replace its description with the brainstorm artifact, preserving
  the old content. When omitted, this run **creates** the card.

## Workflow

1. **Dialogue with the user.** Ask one question at a time to clarify purpose,
   constraints, and success criteria. Do not invent scope the user hasn't stated —
   if something is unclear, ask rather than assume. On a retrofit, read the
   existing card first (`readTask` per
   [`reference/pm-seam.md`](../../reference/pm-seam.md)) and treat its content as
   input to the dialogue.
2. **Draft the brainstorm artifact.** A concise title plus the artifact per the
   seam's Card Data Model:
   - **Brief description** — 1–2 sentences, no heading, that stand alone as the
     task description at a glance.
   - **Collapsed Notes** — a `>>> ### Notes` block of key-finding bullets carrying
     the problem, the motivation/why-now, and success criteria sharply enough that
     a fresh session could spec from the card alone.

   Solution design and implementation detail do **not** belong here — that is
   spec/plan territory.
3. **Confirm with the user.** Present the title and artifact draft and get explicit
   approval. This gate happens **before** any card is created or overwritten —
   never touch the card on a draft the user hasn't seen.
4. **Delegate the write to `/adlc:issue`.** Invoke
   [`/adlc:issue`](../issue/SKILL.md), threading the approved title and
   artifact, this run's `taskRef` when it is a retrofit, and any parent
   (project or milestone) the dialogue happened to surface. That skill owns
   everything from here: the metadata questions its template requires, the
   `createTask` call per `reference/pm-seam.md` (status `Backlog` on create;
   old content preserved into Notes on a retrofit), the URL report, and the
   hand-off to the workflow bridge with `completedStage: brainstorm`. This
   stage makes no PM write and no bridge call of its own — the threaded,
   already-approved draft satisfies `/adlc:issue`'s approval gate, which
   re-prompts only if its metadata dialogue changes the draft.

## Boundaries

- **Never** create or overwrite the card before the user has approved the
  artifact draft.
- **Never** discard an existing card's content on a retrofit — it survives inside
  the Notes dropdown.
- **Never** write code, create a branch, or touch the task's worktree here — that
  starts at `/adlc:execute`.
- **Never** call `createTask` directly from this stage — creation is
  `/adlc:issue`'s surface; this stage's output is the approved draft it
  threads through.
- **Ask First** before broadening scope beyond what the user described.

## Done when

The approved draft has been handed to `/adlc:issue` and, through it, a
`Backlog` card exists (created, or retrofitted in place) whose description is
the brainstorm artifact — a brief 1–2 sentence description plus a collapsed
`### Notes` block — with its metadata set, and the user has its URL.
