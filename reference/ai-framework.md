# The .ai/ Framework

A consuming repo scopes its agent-facing knowledge with `.ai/` directories.
This document is the contract for that framework: it defines every directory
and file an `.ai/` scope may contain, their shapes, and the nesting and
discovery rules — so a repo author can create a valid scope without reading
plugin source, and so the skills that scaffold scopes (`/adlc:init`) and honor
them (the lifecycle skills) implement one definition instead of inventing
their own.

This is the fourth contract file of the plugin, beside
[`METHODOLOGY.md`](../METHODOLOGY.md) (lifecycle vocabulary),
[`CONVENTIONS.md`](../CONVENTIONS.md) (skill authoring), and
[`pm-seam.md`](pm-seam.md) (PM semantics). As with those, skills reference
this contract — no skill restates or redefines what it pins.

## Directory tree

Every scope owns the same tree. All members are optional — a valid scope is
any directory named `.ai/` containing any subset of them; nothing else may
live at a scope's top level:

```
<scope directory>/
└── .ai/
    ├── context.md      # orientation for agents entering the scope
    ├── autonomy.md     # scope-local boundaries on agent independence
    ├── validation.md   # the commands that prove changes in this scope
    ├── lessons.md      # scope-local lessons, same ladder as the root file
    ├── skills/         # repo-authored skills scoped here
    ├── qa/             # QA scenarios for this scope's behavior
    └── product/        # product state as files (initiatives/projects/milestones/issues)
```

The one member already in use is `product/`: the planning-layer skills write
`.ai/product/<tier>s/<kebab-slug>.md` stubs at the repo root when no PM is
configured. That path is unchanged under this contract — it is the root
scope's `product/` member.

Each member's internal shape is pinned in [Members](#members) — one section
per member, and no skill or template redefines a shape this contract pins.

## Scope model

A **scope** is a directory that contains an `.ai/` directory. The scope is
the containing directory, not `.ai/` itself: `apps/web/.ai/` makes
`apps/web/` a scope, and everything under `apps/web/` is inside it.

- **The root scope.** The repo root's `.ai/` is the root scope, covering the
  whole repo. It is the scope `/adlc:init` scaffolds and the one the
  planning-layer skills write `product/` stubs into. A repo with no `.ai/`
  anywhere simply has no scopes — the framework is inert, and nothing in the
  lifecycle requires it.
- **Nesting by containment.** Any directory may be a scope. Scopes nest
  exactly as their directories do — `apps/web/` inside the repo root, a
  deeper `apps/web/legacy/` inside both. There is no registration or
  manifest: the filesystem is the index.
- **A scope speaks for its subtree.** A scope's members describe, constrain,
  and accumulate knowledge about the files beneath its directory — never
  about siblings or ancestors. Knowledge that spans scopes belongs to the
  nearest scope that contains all of it.

## Discovery & precedence

Discovery is a filesystem walk, not configuration:

1. Start from the file or directory being worked on.
2. Walk up toward the repo root, collecting every `.ai/` passed.
3. Every collected scope applies, innermost first.

Precedence is **additive layering**: an inner scope refines the outer ones
rather than replacing them. Where scopes are silent on each other's content,
their members simply accumulate — an agent working in `apps/web/` honors both
`apps/web/.ai/` and the root scope. Where they genuinely conflict — the same
question answered differently — **the nearest scope wins**, because the
author closest to the code holds the most specific truth. An outer scope's
member is never consulted *instead of* a nearer one, only *in addition to*
it.

Work that spans multiple sibling scopes (a cross-cutting refactor touching
`apps/web/` and `apps/api/`) honors each scope for the files inside it, plus
their common ancestors for the whole.

## Scopes and CLAUDE.md

`.ai/` scopes and `CLAUDE.md` files answer different questions, and the
framework keeps them apart:

- **CLAUDE.md is the rules channel.** The root `CLAUDE.md` is the harness —
  loaded automatically, it routes tasks and sets the boundary rules (Always /
  Ask First / Never). Its own guidance for growing areas stands unchanged:
  area-specific *rules* go in a nested `CLAUDE.md`, routed from the root Task
  Router.
- **`.ai/` is the knowledge and state channel.** A scope's members carry what
  agents *know* and *track* about an area — orientation, lessons, validation
  commands, product state — discovered by skills when working there, not
  loaded as harness rules.
- **Scopes refine; they never override.** No `.ai/` member may contradict the
  root `CLAUDE.md`'s boundary rules. `autonomy.md` (the one member that
  borders rule territory) can only *narrow* agent independence inside its
  scope — tighter Ask First, additional Never — it cannot grant what the
  harness forbids. On any conflict between a scope member and any
  `CLAUDE.md`, the `CLAUDE.md` wins; the nearest-wins rule of
  § Discovery & precedence orders scopes among themselves only.

## Commit policy

`.ai/` scopes are **committed by default**. Their whole purpose is shared,
scoped repo knowledge — an uncommitted scope serves one machine and one
session, so lessons don't accumulate and teammates' agents relearn the same
corrections. A consuming repo that wants a private scratch area may ignore a
path inside a scope via `.gitignore`, but the scope itself, and every member
this contract defines, belongs in version control.

## Members

One section per member. All members are optional (see
[Directory tree](#directory-tree)); each is small on purpose — a member earns
depth by being used, not by being specified. At a glance:

- **`context.md`** — orientation: what an agent should know on entering the
  scope.
- **`autonomy.md`** — scope-local boundaries: how independently agents may
  act here.
- **`validation.md`** — the commands that prove a change inside this scope.
- **`lessons.md`** — the scope's lessons loop, same ladder as the root file.
- **`skills/`** — repo-authored skills that apply inside this scope.
- **`qa/`** — QA scenarios describing behavior this scope must keep.
- **`product/`** — product state as files, for repos without a PM configured.

### context.md

Orientation for agents entering the scope: what this area is, how it hangs
together, and the local vocabulary — the knowledge a teammate would give in a
five-minute tour, not rules (rules are `CLAUDE.md`'s, see
[Scopes and CLAUDE.md](#scopes-and-claudemd)) and not API docs the code
already states.

```markdown
# <area name> — Context

<2–4 sentences: what this area is and does, and how its main pieces relate.>

## Landmarks

- `<path>` — <why an agent would go there>

## Vocabulary

- **<term>** — <what it means here, where that isn't obvious>
```

Every section is optional except the H1 and its preamble. A `context.md`
that outgrows a screenful is describing more than one area — split the
scope.

### autonomy.md

Scope-local boundaries on agent independence, in the same three labels the
root harness uses. Per [Scopes and CLAUDE.md](#scopes-and-claudemd) it can
only narrow — tighter Ask First, additional Never; a line that grants what
the harness forbids is invalid:

```markdown
# <area name> — Autonomy

## Always

- <what agents do here without being asked>

## Ask First

- <what needs a human decision in this scope>

## Never

- <what is off-limits in this scope>
```

A label with nothing to add is omitted — unlike the lifecycle's card
artifacts, an autonomy file states only its deltas.

### validation.md

The commands that prove a change inside this scope, smallest first — the
scope-local answer to the root `CLAUDE.md`'s Validation Commands. Agents run
the smallest set that covers what they touched; an outer scope's commands
still apply to files it also covers (additive layering, per
[Discovery & precedence](#discovery--precedence)):

````markdown
# <area name> — Validation

```bash
<command>        # <what it proves, and when it's the right size>
```
````

### lessons.md

The scope's lessons loop. The file shape and entry format are pinned by
[`templates/lessons.md.template`](../templates/lessons.md.template) — the
same header and Context / Problem / Rule / Applies-to entry structure,
verbatim; this contract adds only the scoping rule: an entry lands in the
nearest scope that contains everything its **Applies to** names. The root
`.claude/lessons.md` that `/adlc:init` scaffolds is the repo-wide ladder
described in the root `CLAUDE.md`; a scope's `lessons.md` is the same ladder
running closer to the code.

### skills/

Repo-authored skills that apply inside this scope — the canonical home for a
repo's own skills is `<scope>/.ai/skills/`, and the root scope's
`.ai/skills/` is where repo-wide skills live. One skill per directory,
`<skill-name>/SKILL.md`, in the open agent-skills format pinned by
[`templates/skill.md.template`](../templates/skill.md.template) (kebab-case
`name` matching the directory, trigger-style `description`). Harness
discovery (for Claude Code, the `.claude/skills` symlink described in
[`templates/project-skills-README.md.template`](../templates/project-skills-README.md.template))
points at the root scope's `skills/`; how skills in nested scopes surface to
a harness is wiring that lands with the lifecycle-skills milestone, not
here.

### qa/

QA scenarios describing behavior this scope must keep — plain-language
checks an agent can run against the scope's code, one scenario per file
(`<kebab-slug>.md`). Deliberately minimal until real usage hardens it:

```markdown
# <scenario name>

**Given** <the starting state>
**When** <the action>
**Then** <the observable outcome that must hold>
```

### product/

Product state lives in three tiers mirroring the PM hierarchy —
`initiatives/`, `projects/`, `milestones/` — plus `issues/`, each holding
`<kebab-slug>.md` files. Today this member exists only at the root scope,
written by the planning-layer skills as their no-PM fallback, and each file's
shape is its tier's template (`skills/<tier>/template.md`).

**TBD(ai-product):** the three-tier structure and its alignment with the
no-PM fallbacks is being defined by the extensibility project's
".ai/product/ hierarchy structured" milestone. Until it lands, the paths
above and the tier templates are the whole contract for this member.
