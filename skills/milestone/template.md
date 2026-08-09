# Milestone template

The standardized format for every milestone `/adlc:milestone` produces, and the
file shape of the local mirror at `.ai/product/milestones/<kebab-slug>.md`.
The skill fills this skeleton from the dialogue; it never invents sections
beyond these. A filled copy carries everything the real Linear milestone
needs — no information gap between the local file and the Linear entity. A
worked example lives at [`example.md`](example.md).

## File skeleton

````markdown
---
targetDate: <YYYY-MM-DD, optional>
project: <name of the project this milestone belongs to>
---

# <Name — M<n>: then the checkpoint, 1–4 words, outcome-flavored>

<1–3 sentences of exit criteria — what "done" means for this phase. Anything
more detailed belongs on the milestone's issues.>
````

## Linear mapping

The frontmatter keys use Linear's own field names (the MCP `save_milestone`
action, per `reference/pm-seam.md` § Provider Mapping), so a filled copy maps
onto the real milestone with no translation. Milestones carry a deliberately
small field set — no state, summary, or resources; % complete is computed by
rolling up the milestone's issues and is never set:

| Template part | Linear field | Notes |
|---|---|---|
| `targetDate` | `targetDate` | ISO date; optional |
| `project` | `project` | the parent project — a milestone never spans projects (see `reference/pm-seam.md` § Hierarchy) |
| `# <Name>` H1 | `name` | the milestone's name |
| Everything below the H1 | `description` | the phase-level exit criteria — markdown, Linear renders it natively |

## Rules

- **Name** is the sequence prefix `M<n>: ` (per `reference/pm-seam.md`
  § Hierarchy Naming) followed by 1–4 words, outcome-flavored — a state the
  project reaches, never a task:
  - ✅ `M1: Beta`, `M2: Coach can view`, `M1: Answers single-day lookups`
  - ❌ `Build the query tools`, `Sprint 3`, `Beta` (no sequence prefix)
- **Phase-level only.** The description is exit criteria someone could check
  true or false — what "done" means for this phase. Spec-level detail is
  declined, not stored here; it belongs on the milestone's issues per
  `reference/pm-seam.md` § Hierarchy.
- A milestone's progress is its issues — it sits at 0% until issues are filed
  into it, and % complete rolls up from them; the template carries no status
  field because Linear has none to set.
