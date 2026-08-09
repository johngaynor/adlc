---
name: breakdown-project
description: Use when a project's PRD needs its phase skeleton derived — "break the project into milestones", "derive the phases", "what are the checkpoints". Runs a dialogue deriving the ordered checkpoints from the PRD, then creates them as milestones in the project after one batch approval; filing issues into the phases stays downstream.
---

# Breakdown project

Decompose one project's PRD into its ordered **milestones** — the full phase
skeleton, derived in one pass rather than one checkpoint at a time via
`/adlc:milestone`. Each phase becomes a complete milestone per the milestone
template at [`skills/milestone/template.md`](../milestone/template.md): an
outcome-flavored name, an optional target date, and 1–3 sentences of exit
criteria. Unlike `/adlc:breakdown-initiative`'s shells, nothing is left
pending — a milestone's phase-level description is its whole content; the
depth lives on the issues later filed into each phase. This is a
planning-layer skill operating under the hierarchy in
[`reference/pm-seam.md`](../../reference/pm-seam.md) § Hierarchy; it talks to
the PM through the seam's planning-tier operations only, and creates no
issues — filing issues into the skeleton is
[`/adlc:breakdown-milestone`](../breakdown-milestone/SKILL.md)'s job.

## Arguments

- `projectRef` (optional) — the project's URL, ID, or name, threaded in when
  invoked from `/adlc:project`'s closing hand-off. When standalone and
  omitted, default to `.adlc/config.json`'s `pm.project` and confirm that
  default as part of step 4's approval; when neither resolves, ask the user
  which project to break down.

## Workflow

1. **Resolve the project.** Per the Arguments rule. Load its PRD as dialogue
   context via `readProject` — with no PM configured, the project may instead
   be a draft under `.ai/product/projects/`; read that. A project with no PRD
   yet (a shell still carrying its pending-marker) is a question, not a
   refusal: phases derived without a PRD are guesses, so recommend running
   `/adlc:project` first; the user may override and continue from the
   dialogue alone.
2. **Pre-flight the existing skeleton.** With Linear configured, call
   `listMilestones(projectRef)` per `reference/pm-seam.md` and show any
   existing checkpoints in order. New milestones always land after them — the
   seam exposes no reordering — and a project that already has checkpoints
   makes this run additive, never editorial: existing milestones are never
   modified here.
3. **Derive the phases in dialogue.** One question at a time, propose the
   ordered phases the PRD implies and refine them with the user. Each phase
   gets the milestone template's fields
   ([`skills/milestone/template.md`](../milestone/template.md)): a **name**
   (the `M<n>: ` prefix per the seam's § Hierarchy Naming — numbering
   continues after the step 2 checkpoints — then 1–4 words, outcome-flavored:
   a state the project reaches, never a task),
   a **description** (1–3 sentences of exit criteria), and a **target date**
   only when the user has a real one. Settle the order here — creation order
   is checkpoint order, and the order fixes each phase's `n`. Spec-level detail is declined, not stored: it belongs
   on the phase's issues, per the seam's § Hierarchy.
4. **Present the skeleton for approval.** The full ordered list — names, exit
   criteria, dates, and where it lands relative to the existing checkpoints —
   approved as a set before any write. A name colliding with an existing
   milestone is resolved here: **adopt** that checkpoint as the phase (leave
   it untouched, skip its create) or **rename** the new one — never a silent
   retrofit. Iterate until approved.
5. **Create the skeleton.**
   - **Linear configured:** one `saveMilestone` per phase, per
     `reference/pm-seam.md` — create mode only (no `milestoneRef` is ever
     passed), called serially in the approved order, since creation order is
     checkpoint order. Verify and report each result; a failed create is
     reported with which phases already exist, never silently dropped.
   - **No PM configured** (no `pm` block with `"provider": "linear"` in
     `.adlc/config.json`): write each phase as a stub at
     `.ai/product/milestones/<kebab-slug>.md` in the milestone template's
     file skeleton — the frontmatter (`targetDate`, `project`), the
     `# <Name>` H1, and the exit criteria as the body — creating directories
     as needed; the report lists them in checkpoint order, which the
     filesystem alone doesn't carry.
6. **Report and point downstream.** List the created milestones in checkpoint
   order — URLs constructed per the seam's Provider Mapping
   (`<project-url>/milestone/<milestoneRef>`), or file paths — and close by
   noting each sits at 0% until issues are filed into it: deriving those
   issues from the PRD is `/adlc:breakdown-milestone`, which consumes this
   skeleton one checkpoint at a time.

## Boundaries

- **Never** write to the PM or the fallback files before the user approves
  the full skeleton.
- **Never** accept spec-level detail into a milestone description — exit
  criteria only, per the milestone template; depth belongs on the phase's
  issues.
- **Never** modify, rename, or reorder an existing milestone — this skill is
  additive; a same-name hit is resolved at the approval gate (adopt or
  rename), and no `milestoneRef` is ever passed to `saveMilestone`.
- **Never** create issues or file issues into milestones here — that is
  `/adlc:breakdown-milestone`'s job.
- **Ask First** before deriving phases beyond what the PRD states.

## Done when

Every approved phase exists as a milestone in the project, in the approved
order after any pre-existing checkpoints (or as template-shaped stubs under
`.ai/product/milestones/` with no PM), each create result is reported, and
the user knows the skeleton fills downstream — issues derived from the PRD,
filed into the phases by `/adlc:breakdown-milestone`.
