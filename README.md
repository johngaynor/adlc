# ADLC — AI Development Life Cycle

A portable engineering harness for AI coding agents, packaged as a **Claude Code
plugin**. Install it into any repo to get an opinionated `CLAUDE.md` (with a Task
Router and boundary-labeled rules), plus skills for spec-first development, PR
discipline, and a self-improvement lessons loop.

The methodology is deliberately framework-agnostic — it works on a TypeScript
monorepo, a Python service, or a mobile app. See [`METHODOLOGY.md`](./METHODOLOGY.md)
for the five ideas it's built on.

## Install

```shell
/plugin marketplace add johngaynor/adlc
/plugin install adlc@adlc
```

Then, inside any project you want to harness:

```shell
/adlc:init
```

`/adlc:init` detects your stack and scaffolds an opinionated `CLAUDE.md`,
a `.claude/lessons.md`, and permission settings (a committed git/gh allowlist
plus per-user MCP grants for the servers it detects) — a strong starting
point you grow from: lessons
accumulate, recurring ones become `CLAUDE.md` rules, and whole workflows graduate
into project skills via `/adlc:add-skill`. It can also connect the repo to
**Linear** — the one PM ADLC supports — which unlocks the lifecycle below.

## The ADLC lifecycle

Five stages carry a task from a rough idea to a merged PR, each its own skill:

```
brainstorm → spec → plan → execute → pr
```

- **`/adlc:brainstorm`** — sharpen a rough idea into a crisp problem statement,
  classify which level of the hierarchy it belongs at (initiative / project /
  milestone / issue), and land it there: an issue-sized idea becomes the task's
  issue — a brief 1–2 sentence description with key findings in a collapsed
  `### Notes` block, status `Backlog` — while anything bigger becomes a
  metadata-only shell handed to its construct skill.
- **`/adlc:spec`** — research and write the specification onto that same issue
  (`# Specification` — summary paragraph, collapsible topic sections, and a
  Risks & unknowns dropdown).
- **`/adlc:plan`** — turn the spec into an ordered, phased plan and a progress
  checklist (`# Technical plan`, `# Progress`), status `Todo`.
- **`/adlc:execute`** — create the task's branch and git worktree, then work the
  plan phase by phase, ticking `# Progress` live as each phase lands, status
  `In Progress`.
- **`/adlc:pr`** — validate, commit, push, and open the PR; it links back to the
  task's issue (Linear auto-links from the branch name), and the issue
  advances to `In Review`. A background
  poller then watches the PR, dispatches `/adlc:pr-feedback` when new review
  comments appear, clears trivial merge conflicts via
  `/adlc:pr-resolve-conflict`, and moves the issue to `Done` when it merges
  (`/adlc:cleanup` is the safety net if the session ends first).

Stages hand off to each other through the workflow bridge, **`/adlc:next`**: each
stage ends by offering *Move to next / Run to PR / Review first / Stop here*, so
you never have to remember the next command — and `/adlc:next` on its own
resumes a task at whatever comes next. Choosing **Run to PR** sets that task's
autonomy horizon: every remaining stage chains automatically through to the
open PR, which becomes your review surface. The execute→pr hop never prompts in
any mode — once a plan is approved and executed, the PR follows immediately —
so the plan hand-off is the last decision point in every task's lifecycle.

**The task's issue is the live workspace.** One Linear issue is the whole
record for a task while it's in flight — its description holds the canonical
artifacts (the brainstorm preamble with its Notes dropdown, the
`# Specification` block, and the `# Technical plan` / `# Progress` / `# Outcome`
sections), upserted in place as each stage runs. Every lifecycle skill talks to
the PM through a single seam (`reference/pm-seam.md`), which keeps the PM
touchpoint in one place while letting skills lean on Linear-native constructs.

**The issue is the durable record.** When the PR merges, the card simply closes —
the full spec, plan, and progress history stay on the (now `Done`) issue;
the repo carries only the merged code and its PR description.

Task identity is derived, never a shared pointer: before code exists it's the
issue held in the agent's own session; once `/adlc:execute` creates the
task branch, the branch name (`<initials>/<issue-identifier>-<slug>`) is what
every later stage parses to find the task. Parallel tasks never collide.

**Above the issue lifecycle sits the planning layer** — initiative → project →
milestone → issue, delineated in `reference/pm-seam.md` § Hierarchy.
`/adlc:initiative` drafts the strategic goal; `/adlc:project` creates (or
retrofits) the Linear project one level down, writing the **PRD** as its
description and anchoring it to its initiative; `/adlc:breakdown-project`
derives the PRD's milestone phase skeleton; `/adlc:issue` creates one
task-sized issue under its project and milestone — the tier's creation
primitive, which `/adlc:brainstorm` delegates to. Breaking a whole PRD down
into issues filed into those phases is the next stage of that top-down flow
(not yet implemented).

> **Requires: Linear.** `/adlc:brainstorm`'s issue path through `/adlc:execute` need Linear
> connected for the target repo (via the Linear MCP), set up in `/adlc:init`'s
> PM step and recorded in `.adlc/config.json`. Without it, `/adlc:pr`,
> `/adlc:add-lesson`, `/adlc:initiative`, and `/adlc:project` still work
> standalone with no PM configured, and `/adlc:brainstorm`'s above-issue shells
> fall back to `.ai/product/` stubs — the root scope's product member, per
> [`reference/ai-framework.md`](reference/ai-framework.md).

## Skills

| Skill | What it does | Status |
|-------|--------------|--------|
| `/adlc:init` | Scaffold the harness into the current repo (incl. permission settings); optionally connect Linear as the PM | ✅ implemented |
| `/adlc:brainstorm` | Sharpen an idea, classify its hierarchy level, then hand an issue-sized draft (brief description + collapsed Notes) to `/adlc:issue` for creation — or create a metadata-only shell for its construct skill | ✅ implemented |
| `/adlc:spec` | Research and write the task's specification into its issue (`# Specification`) | ✅ implemented |
| `/adlc:plan` | Write the phased plan and progress checklist into the issue (`# Technical plan`, `# Progress`) | ✅ implemented |
| `/adlc:execute` | Branch/worktree the task and work the plan phase-by-phase, ticking the issue live | ✅ implemented |
| `/adlc:pr` | Validate, branch, commit, and open a PR; advances a resolved task to `In Review` and spawns the post-merge poller that closes it | ✅ implemented |
| `/adlc:add-lesson` | Capture a correction as a durable lesson | ✅ implemented |
| `/adlc:add-skill` | Author a project skill (canonical home `<scope>/.ai/skills/` per `reference/ai-framework.md`; asks where to write until discovery wiring lands) — graduates skill-sized lessons | ✅ implemented |
| `/adlc:cleanup` | Sweep merged task worktrees (and their branches) and move merged-PR issues to `Done` | ✅ implemented |
| `/adlc:pr-resolve-conflict` | Resolve a PR's trivial merge conflicts (merge-from-main, validated, plain push); escalate anything non-trivial | ✅ implemented |
| `/adlc:pr-feedback` | Address every in-scope human comment on a PR — implement with validated plain-pushed commits, or reply with merits-based pushback; poller-dispatched or standalone | ✅ implemented |
| `/adlc:initiative` | Sharpen a strategic goal and create the Linear initiative (templated Name + Description + card fields); with no PM configured, writes it to `.ai/product/initiatives/` | ✅ implemented |
| `/adlc:project` | Define a shippable chunk and write its PRD as the Linear project's description (create or retrofit, initiative-anchored); with no PM configured, writes it to `.ai/product/projects/` | ✅ implemented |
| `/adlc:breakdown-initiative` | Enumerate an initiative's contributing chunks and create them as initiative-attached shell projects — card metadata only, description "PRD pending"; with no PM configured, writes template-shaped stubs to `.ai/product/projects/` | ✅ implemented |
| `/adlc:milestone` | Define an ordered checkpoint in a project and create (or retrofit) the templated Linear milestone after a confirm gate; with no PM configured, writes it to `.ai/product/milestones/` | ✅ implemented |
| `/adlc:breakdown-project` | Derive a project PRD's ordered phase skeleton and create the milestones after one batch approval; with no PM configured, writes template-shaped stubs to `.ai/product/milestones/` | ✅ implemented |
| `/adlc:breakdown-milestone` | Derive a milestone's task-sized issues from its exit criteria + the PRD and file them into the checkpoint via `/adlc:issue` after one batch approval, verified by read-back | ✅ implemented |
| `/adlc:issue` | Create (or retrofit) one task-sized issue — metadata (project, milestone, labels) + summary top section only, pointing at spec → plan for the rest; with no PM configured, writes it to `.ai/product/issues/` | ✅ implemented |

## Project skills — extending the harness

A harnessed repo can ship its *own* agent skills alongside the plugin's, in the
open agent-skills format. Their canonical home is `<scope>/.ai/skills/`,
pinned in [`reference/ai-framework.md`](reference/ai-framework.md); the
discovery wiring lands with the extensibility milestones, so for now
`/adlc:init` scaffolds nothing for it and `/adlc:add-skill` asks where to
write. See METHODOLOGY.md § "Extending the harness with project skills".

## Updating

This plugin uses explicit versioning (`.claude-plugin/plugin.json` → `version`).
Bump it for a release; consumers pull it with:

```shell
/plugin marketplace update adlc
/reload-plugins
```

During active development you can omit `version` so every commit is a new version.

---

## Repo layout

```
adlc/
├── .claude-plugin/
│   ├── plugin.json          # plugin manifest
│   └── marketplace.json     # marketplace listing (this repo is its own marketplace)
├── METHODOLOGY.md           # the spine — the five ideas; every skill quotes this
├── CONVENTIONS.md           # how to author skills in this plugin (the contract)
├── reference/
│   ├── pm-seam.md           # the PM operation contract every lifecycle skill consumes
│   ├── ai-framework.md      # the .ai/ scope contract — tree, members, discovery
│   └── ai-framework-example.md  # the contract's worked example (filled scopes)
├── templates/               # files the skills render into a target repo
│   ├── CLAUDE.md.template
│   ├── lessons.md.template
│   ├── skill.md.template    # skeleton /adlc:add-skill renders project skills from
│   ├── settings.json.template # committed git/gh permission allowlist init scaffolds
│   └── project-skills-README.md.template
└── skills/
    ├── init/                # the opinionated scaffolder (reference skill)
    ├── brainstorm/          # lifecycle: idea → task issue
    ├── spec/                # lifecycle: idea → specification
    ├── plan/                # lifecycle: spec → phased plan + progress checklist
    ├── execute/             # lifecycle: plan → branch/worktree → committed code
    ├── pr/                  # lifecycle: validate → branch → commit → PR → post-merge poller
    ├── next/                # the workflow bridge: stage → stage hand-off
    ├── initiative/          # planning layer: strategic goal → created Linear initiative
    ├── project/             # planning layer: shippable chunk → PRD as the project description
    ├── breakdown-initiative/  # planning layer: initiative → attached shell projects (PRDs pending)
    ├── milestone/           # planning layer: one ordered checkpoint → templated milestone in a project
    ├── breakdown-project/   # planning layer: project PRD → ordered milestone phase skeleton
    ├── breakdown-milestone/ # planning layer: milestone exit criteria + PRD → issues filed into the checkpoint
    ├── issue/               # planning layer: one task-sized change → metadata + top section (creation, incl. brainstorm's)
    ├── add-lesson/          # self-improvement: correction → lesson
    ├── add-skill/           # self-improvement: lesson/workflow → project skill
    ├── cleanup/             # utility: sweep merged worktrees, branches, and stale cards
    ├── pr-resolve-conflict/   # utility: trivial PR merge-conflict resolution
    └── pr-feedback/         # utility: address every PR review comment — implement or push back
```

## Contributing / parallel work streams

The original four v0.1 skills (streams A–D below) are implemented, and the
lifecycle skills (see "The ADLC lifecycle" above) have since been added
alongside them. When adding or changing a skill, read
[`CONVENTIONS.md`](./CONVENTIONS.md) (skill format) and
[`METHODOLOGY.md`](./METHODOLOGY.md) (vocabulary), and use `skills/init/SKILL.md` as
the worked example.

| Stream | File | Status |
|--------|------|--------|
| **A — Init scaffolder** | `skills/init/SKILL.md` + `templates/` | ✅ implemented (reference skill) |
| **B — Spec workflow** | `skills/spec/SKILL.md` — superseded by the lifecycle; specs live on the task's issue | ✅ implemented |
| **C — PR workflow** | `skills/pr/SKILL.md` | ✅ implemented |
| **D — Lessons loop** | `skills/add-lesson/SKILL.md` | ✅ implemented |
| **E — Docs & dogfood** | this README + a throwaway test repo | ⏳ in progress |

## License

MIT — see [LICENSE](./LICENSE).
