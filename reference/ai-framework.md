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

**TBD(ai-members):** each member's filename is fixed by the tree above; its
internal shape is pinned in a per-member section of this contract, pending.
Until a member's section lands, its filename reserves the slot and its
one-line purpose above is its whole definition.
