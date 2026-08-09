---
name: breakdown-initiative
description: Use when an initiative needs its contributing projects enumerated — "break the initiative into projects", "enumerate the chunks", "what projects serve this goal". Runs a dialogue proposing the shippable chunks, then creates them as initiative-attached shell projects — card metadata only — whose PRDs come later via /adlc:project.
---

# Breakdown initiative

Decompose an initiative's goal into its contributing **projects** — the chunk
enumeration `/adlc:initiative` deliberately excludes. Each chunk becomes a
**shell project**: the card's metadata layer — the frontmatter fields of the
project template at [`skills/project/template.md`](../project/template.md) —
attached to the initiative, carrying a pending-marker instead of a PRD. Shells
are deliberately thin — the description body is the PRD's home, and the PRD is
`/adlc:project`'s job, run per shell when its turn comes. This is a
planning-layer skill operating under the hierarchy in
[`reference/pm-seam.md`](../../reference/pm-seam.md) § Hierarchy; it talks to
the PM through the seam's planning-tier operations only.

## Arguments

- `initiativeRef` (optional) — the initiative's name or slug, threaded in when
  invoked from `/adlc:initiative`'s closing hand-off. When standalone and
  omitted, resolve it via `listInitiatives()` per `reference/pm-seam.md` and
  ask the user which initiative to break down.

## Workflow

1. **Resolve the initiative.** Per the Arguments rule. Load its outcome
   statement and success criteria as dialogue context via `readInitiative` —
   with no PM configured, the initiative may instead be a draft under
   `.ai/product/initiatives/`; read that.
2. **Enumerate the chunks in dialogue.** One question at a time, propose and
   refine the contributing projects. Each chunk gets a **name** — carrying the
   initiative's `<Ref>: ` shorthand prefix per the seam's § Hierarchy Naming:
   agree the shorthand once in this dialogue (reusing what already-attached
   siblings carry, if any) and apply it to every chunk — and its
   **metadata layer** — the frontmatter fields of
   [`skills/project/template.md`](../project/template.md): `summary` (the
   chunk's outcome, 1–2 sentences, max 255 chars), `state` (default `Backlog`
   for a shell — override only when the user has already sequenced the work),
   and `targetDate` when the user has a real date; `resources` only when the
   user volunteers URLs, never solicited. Hold every chunk to the project
   bar of the seam's Hierarchy decision test: a deliverable with an end — a
   domain that never completes belongs to labels, and something issue-sized
   belongs in `/adlc:brainstorm`. Do not write PRD content here: no
   requirements, no user flows — that depth is `/adlc:project`'s.
3. **Present the breakdown for approval.** The full list — chunk names, card
   fields, and the initiative they attach to — approved as a set before
   any write. Iterate until approved.
4. **Create the shells.**
   - **Linear configured:** one `saveProject` per chunk, per
     `reference/pm-seam.md` — passing the chunk's card fields (`summary`,
     `state`, `targetDate`, `links` from `resources`), attached to the
     initiative. The description is only the marker
     `PRD pending — run /adlc:project <name>` — the one-liner lives in
     `summary`, never pasted into the description, per the template's rule.
     Verify and report each attach result; a failed attach (name mismatch) is
     reported with the corrective step (paste the exact initiative name),
     never silently dropped.
   - **No PM configured** (no `pm` block with `"provider": "linear"` in
     `.adlc/config.json`): write each shell as a stub at
     `.ai/product/projects/<kebab-slug>.md` in the template's file skeleton —
     the frontmatter filled with the chunk's card fields (`initiative`
     included), the `# <Name>` H1, and the same pending-marker as the body —
     creating directories as needed. A later `/adlc:project` retrofit fills
     the body in place.
5. **Report and point downstream.** List the created shells (URLs or file
   paths) and close by noting the next step: run `/adlc:project <shell>` to
   retrofit each shell with its full PRD, starting with whichever chunk the
   user wants to build first.

## Boundaries

- **Never** write to the PM or the fallback files before the user approves the
  full breakdown.
- **Never** write PRD content — shells carry a name, the template's card
  fields, and the pending-marker description, nothing more; depth belongs to
  `/adlc:project`.
- **Never** paste card-field values into the description — metadata lives in
  the fields (or the stub's frontmatter), per the template's Linear mapping.
- **Never** create issues, milestones, or initiatives here — this skill only
  creates shell projects and attaches them.
- **Ask First** before widening the breakdown beyond the initiative's stated
  goal.

## Done when

Every approved chunk exists as a shell project attached to the initiative,
carrying its card fields and the pending-marker description (or as a
template-shaped stub under `.ai/product/projects/` with no PM), each attach
result is reported, and the user knows the next step is `/adlc:project` per
shell.
