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
