# Project template

The standardized format for every project `/adlc:project` produces, and the
file shape of the local mirror at `.ai/product/projects/<kebab-slug>.md`.
The skill fills this skeleton from the dialogue; it never invents sections
beyond these. A filled copy carries everything the real Linear project
needs — no information gap between the local file and the Linear entity; the
body below the H1 is the **PRD**. A worked example lives at
[`example.md`](example.md).

## File skeleton

````markdown
---
state: <Backlog | Planned | In Progress | Paused | Completed | Canceled>
targetDate: <YYYY-MM-DD>
summary: <1–2 sentences, max 255 chars — what ships and the gap it closes>
initiative: <name of the initiative this project serves, if any>
resources:
  - <URL to other relevant context — e.g. the design file with the UI flows>
---

# <Name — the shippable chunk, named by its deliverable; `<Ref>: ` prefix when initiative-attached>

> <One-sentence outcome — what ships when this project is done.>

## Problem

<What hurts today and for whom — the gap this project closes.>

## Requirements

<Product-level requirements: what it must do, not how. Bullets.>

## User flows

<The key flows, step by step from the user's point of view.>

## Out of scope

<What this project deliberately does not cover.>

## Success criteria

- <Observable check #1 — something you could verify true or false>
- <Observable check #2>
- <…>

## Delivery

- **Mode:** <everyone — each issue is prod-safe and lands on the default
  branch as it completes | gated — prod-safe behind the named package or
  feature flag | feature branch — intermediate states aren't prod-safe; work
  accumulates on the named branch>
- **Branch:** <required in feature-branch mode — the integration branch every
  issue merges into, convention `feat/<project-slug>`; omit the line otherwise>
- **User testing:** <optional — who tests, for how long, and what graduates it
  to full release; omit the line when there is no testing period>
````

## Linear mapping

The frontmatter keys use Linear's own field names (the MCP `save_project`
action, per `reference/pm-seam.md` § Provider Mapping), so a filled copy maps
onto the real project with no translation. Frontmatter values are project
fields — **never pasted** into the description. The project's team comes from
`.adlc/config.json`, never the template:

| Template part | Linear field | Notes |
|---|---|---|
| `state` | `state` | `Backlog`, `Planned`, `In Progress`, `Paused`, `Completed`, `Canceled` by default — project statuses are workspace-configurable; a renamed state maps by position |
| `targetDate` | `targetDate` | ISO date |
| `summary` | `summary` | the project card's short summary; max 255 chars |
| `initiative` | — | not a scalar field: attached via the project's initiative fields (`addInitiatives` on create, `setInitiatives` on retrofit) |
| `resources` | — | not a scalar field: each entry becomes an external link attachment (`links`, `{url, title}`); material too heavy for a link becomes a project document (`attachProjectDoc`) |
| `# <Name>` H1 | `name` | the project's name |
| Everything below the H1 | `description` | the PRD — markdown, Linear renders it natively |

## Rules

- **Name** is the shippable chunk, named by its deliverable — short and
  concrete; when the project serves an initiative, it carries that
  initiative's `<Ref>: ` shorthand prefix per `reference/pm-seam.md`
  § Hierarchy Naming (freeform when unattached):
  - ✅ `Coaching: Weekly check-in flow`, `Coaching: Coach dashboard`
    (attached), `Offline logging` (unattached)
  - ❌ `Q3 improvements`, `Misc fixes`, `Training` (a domain that never
    completes is a label, not a project — see `reference/pm-seam.md`
    § Hierarchy)
- The blockquote opener is the glanceable one-liner — the same convention as an
  adlc card's preamble, at the project level.
- **Product-level only.** No solution design, no phase breakdown, no issue
  list — engineering lives on the project's issues (their `# Specification` /
  `# Technical plan` blocks), and phasing becomes milestones at the breakdown
  stage. If a sentence tells an engineer *how* to build it, it doesn't belong
  in the PRD.
- Success criteria are observable checks, not vibes — they are what project
  updates report against, and what makes "is this shipped?" answerable.
- **Delivery is the landing decision, machine-read.** `**Mode:**` holds exactly
  one of `everyone`, `gated`, or `feature branch` — the code stages resolve
  their git base branch from it per `reference/pm-seam.md` § Delivery
  Resolution, so the labeled lines stay labeled lines, never prose. `gated`
  names its package or flag; `feature branch` requires the `**Branch:**` line.
  A missing section simply means the default branch — existing PRDs need no
  migration.
