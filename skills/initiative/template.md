# Initiative template

The standardized format for every initiative `/adlc:initiative` produces, and
the file shape of the local mirror at `.ai/product/initiatives/<kebab-slug>.md`.
The skill fills this skeleton from the dialogue; it never invents sections
beyond these. A filled copy carries everything the real Linear initiative
needs — no information gap between the local file and the Linear entity. A
worked example lives at [`example.md`](example.md).

## File skeleton

````markdown
---
status: <Proposed | Planned | Active | Completed | Canceled>
targetDate: <YYYY-MM-DD>
summary: <1–2 sentences, max 255 chars — the current state, and a brief justification for change>
documents:
  - <URL to other relevant context — e.g. the full business strategy doc>
---

# <Name — outcome-phrased success statement>

> <One-sentence outcome statement — what is true when this initiative is complete.>

## Why now

<The motivation: what hurts today, what this unlocks, why this beats waiting.>

## Success criteria

- <Observable check #1 — something you could verify true or false>
- <Observable check #2>
- <…>
````

## Linear mapping

The frontmatter keys use Linear's own field names (the MCP `save_initiative`
action, per `reference/pm-seam.md` § Provider Mapping), so a filled copy maps
onto the real initiative with no translation. Frontmatter values are initiative
fields — **never pasted** into the description:

| Template part | Linear field | Notes |
|---|---|---|
| `status` | `status` | one of `Proposed`, `Planned`, `Active`, `Completed`, `Canceled` |
| `targetDate` | `targetDate` | ISO date |
| `summary` | `summary` | the initiative card's short description; max 255 chars |
| `documents` | — | not an initiative field: each entry is a Linear document attached to the initiative (or an external link) |
| `# <Name>` H1 | `name` | the initiative's name |
| Everything below the H1 | `description` | markdown — Linear renders it natively |

## Rules

- **Name** is outcome-phrased: a success statement describing the state of the
  world when the initiative is complete, never an activity:
  - ✅ "Athlete can ask the app questions about their own data"
  - ✅ "My coach can run my prep entirely through the app"
  - ❌ "Improve coach features", "Work on data quality"
- The blockquote opener is the glanceable one-liner — the same convention as an
  adlc card's preamble, one level up.
- Success criteria are observable checks, not vibes — they are what initiative
  health updates report against, and what makes "is this done?" answerable.
- **No Contributing-projects section.** Linear renders attached projects
  natively on the initiative; enumerating chunks belongs to the downstream PRD
  stage, not here.
