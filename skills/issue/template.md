# Issue template

The standardized format for every issue `/adlc:issue` produces, and the file
shape of the local mirror at `.ai/product/issues/<kebab-slug>.md`. The skill
fills this skeleton from the dialogue; it never invents sections beyond
these. A filled copy carries everything the real Linear issue needs at
creation — no information gap between the local file and the Linear entity.
The body below the H1 is the **brainstorm top section** only: the issue is
the lifecycle's living card, and every later block (`# Specification`,
`# Technical plan`, `# Progress`, `# Outcome`) is appended by its own stage
per `reference/pm-seam.md` § Card Data Model — the template deliberately
stops where the lifecycle takes over. A worked example lives at
[`example.md`](example.md).

## File skeleton

````markdown
---
status: <Backlog | Todo | In Progress | In Review | Done>
labels:
  - <label name, if any>
project: <name of the project this issue belongs to — the standard path>
milestone: <checkpoint within that project, if any>
---

# <Name — one task-sized change, concrete and verb-flavored>

<1–2 sentence task description — stands alone at a glance.>

>>> ### Notes
- <problem, motivation, and success criteria — sharp enough that a fresh
  session could spec from the card alone>
>>>
````

## Linear mapping

The frontmatter keys use Linear's own field names (the MCP `save_issue`
action, per `reference/pm-seam.md` § Provider Mapping), so a filled copy maps
onto the real issue with no translation. Frontmatter values are issue
fields — **never pasted** into the description. The issue's team comes from
`.adlc/config.json`, never the template:

| Template part | Linear field | Notes |
|---|---|---|
| `status` | `state` | `Backlog` at creation; later states are set by the lifecycle stages, per `reference/pm-seam.md` § Status Mapping — never authored here |
| `labels` | `labels` | Linear's label update replaces the full set, so a retrofit reads and appends per the seam's append-before-write rule |
| `project` | `project` | the parent project — the standard path; an unattached issue is the exception |
| `milestone` | `milestone` | a checkpoint within that `project` — never set without it (a milestone never spans projects, see `reference/pm-seam.md` § Hierarchy) |
| `# <Name>` H1 | `title` | the issue's title |
| Everything below the H1 | `description` | the brainstorm top section — the untitled preamble plus its collapsed Notes; later stages append their own blocks below it |

## Rules

- **Name** is one task-sized change per the § Hierarchy decision test — one
  agent could spec → plan → PR it:
  - ✅ `Resolve relative date phrases`, `Add the export button`
  - ❌ `Improve the chatbot` (project-sized), `Q3 fixes` (a label, not a task)
- **Top section only.** No solution design, no phase breakdown — the
  specification and plan are written by `/adlc:spec` and `/adlc:plan` onto
  this same card; anything that answers *how* belongs to them.
- The Notes bullets carry problem, motivation, and success criteria sharply
  enough that a fresh session could run `/adlc:spec` from the card alone.
