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
status: <Planned | Active | Completed>
target-date: <YYYY-MM-DD>
short-description: <1–2 sentences — the current state, and a brief justification for change>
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

The frontmatter holds the app-side attributes — fields set in Linear's UI,
**never pasted** into the description. Everything below the frontmatter maps
1:1 onto the initiative itself:

| Template part | Linear attribute | How it's set |
|---|---|---|
| `status` | Status | app-side field |
| `target-date` | Target Date | app-side field |
| `short-description` | Short Description | app-side field |
| `documents` | Documents | linked/attached in the app |
| `# <Name>` H1 | Name | typed as the initiative's name |
| Everything below the H1 | Description | pasted verbatim — Linear renders it natively |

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
