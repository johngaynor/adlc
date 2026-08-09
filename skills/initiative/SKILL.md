---
name: initiative
description: Use when the user wants to create or define an initiative — the strategic goal layer above projects ("create an initiative", "define an initiative", "new strategic goal"). Runs a sharpening dialogue, then creates (or retrofits) the initiative in the configured PM with the templated Name + Description, and hands off to attaching or breaking down its projects.
---

# Initiative

Sharpen an outcome-level goal into a created initiative — the strategic layer
above projects, where one goal is served by several shippable chunks. This is
a standalone utility skill, not a lifecycle stage: it runs the defining
dialogue, then creates the initiative via `saveInitiative` per
[`reference/pm-seam.md`](../../reference/pm-seam.md). Once it exists, the
closing hand-off can attach existing projects or invoke
`/adlc:breakdown-initiative` to enumerate new ones; PRD depth stays downstream
with `/adlc:project`.

## Arguments

- `goalSeed` (optional) — free text describing the rough goal, used to open the
  dialogue. When omitted, ask what goal the user has in mind.

## Workflow

1. **Open the dialogue.** Start from `goalSeed` (or ask for the goal) and
   proceed one question at a time, per the same dialogue discipline as
   `/adlc:brainstorm`: clarify, never invent scope the user hasn't stated.
2. **Apply the sizing gate.** Early on, ask the yes/no sizing question: does
   this goal plausibly need *more than one* shippable chunk of work to achieve?
   This is a sizing judgment only — do not enumerate the chunks. If the answer
   is single-chunk, recommend a plain project instead and offer to stop; the
   user may override and continue. The gate is soft — never refuse.
3. **Sharpen the template's sections**, in whatever order the conversation
   naturally surfaces them, until each clears its bar in
   [`template.md`](template.md):
   - **Name + `summary`** — the Name phrased as a state of the world, not an
     activity ("my coach can run my prep entirely through the app", not
     "improve coach features"); the `summary` giving the current state and a
     brief justification for change.
   - **Deadline** — is there a real date? If so, what drives it and what
     happens on a miss (hard or soft); if not, the section is `No deadline.`
   - **Success criteria** — observable checks someone could verify true or
     false; not vibes.
   - **Business Impact and User Impact** — draft both four-axis blocks from
     what the dialogue has already surfaced and present them for correction,
     using the template's per-axis bars as the rubric; ask directly only about
     axes the conversation can't answer, never as eight serial questions.

   Stop there: no project breakdown, no solution design — those belong to the
   downstream stages.
4. **Draft against the template.** Render the ingredients into the format
   defined in [`template.md`](template.md) — the Name, the Description body,
   and the card fields (`summary`, `targetDate`, `status`) — and present the
   draft for the user's approval. Iterate until approved. A worked example
   lives at [`example.md`](example.md).
5. **Create the initiative.** Read the consuming repo's `.adlc/config.json`
   and branch on the same detection the lifecycle stages use:
   - **Linear configured** (`pm` block with `"provider": "linear"`): pre-flight
     with `listInitiatives()` per `reference/pm-seam.md` — a same-name hit
     becomes a question (retrofit it, or rename), never a duplicate. Then call
     `saveInitiative(name, description, summary, targetDate, status)` and
     report the initiative's URL. If the call fails because Initiatives aren't
     enabled in the workspace, say so — the fix is Settings → Initiatives in
     the app — and fall back to delivering the draft as a copyable block.
     Entries under the draft's `documents` are linked in the app afterward;
     the seam attaches documents at the project tier only.
   - **No PM configured:** write the draft to
     `.ai/product/initiatives/<kebab-slug>.md` (slug derived from the Name),
     creating directories as needed, and report the path. This is the only
     file write this skill makes.
6. **Hand off.** After delivery, present the next step as a prompt (use the
   AskUserQuestion tool; fall back to a plain-text question if unavailable):
   - **Add existing projects** — offered only when Linear is configured and
     the initiative was created (or already existed). List the configured
     team's projects (Linear MCP `list_projects`), let the user pick any
     number, then attach each via `saveProject`'s initiative fields per
     `reference/pm-seam.md`, referencing the initiative created in step 5.
     Verify and report each attach result; a failed attach is reported with
     the corrective step, never silently dropped.
   - **Breakdown into new projects** — invoke `/adlc:breakdown-initiative`,
     threading the initiative's name. Its own no-PM fallback covers the
     draft-only path, so this option is available in both modes.
   - **Stop here** — end cleanly; the initiative stands alone with no
     projects yet.

## Boundaries

- **Never** create or update the initiative before the user has approved the
  draft — the approval gate in step 4 happens first, always.
- **Never** enumerate the project breakdown or design solutions — the dialogue
  ends at the goal level; enumeration is `/adlc:breakdown-initiative`'s job.
- **Ask First** before widening scope beyond the goal the user described.

## Done when

The initiative exists in the configured PM with the templated Name,
Description, and card fields (or, with no PM, as
`.ai/product/initiatives/<kebab-slug>.md`), the user has its URL or path, and
the hand-off prompt has resolved: existing projects attached (each result
reported), `/adlc:breakdown-initiative` invoked, or Stop here chosen.
