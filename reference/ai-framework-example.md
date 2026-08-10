# The .ai/ Framework — worked example

A filled copy of [`ai-framework.md`](ai-framework.md) — the same
template/example pairing the skills use (`template.md` beside `example.md`).
The scenario is a small monorepo, **acme**, with a web app and an API:

```
acme/
├── CLAUDE.md               # the harness — rules channel, unchanged by .ai/
├── .ai/                    # the root scope (§ Scope model)
├── apps/
│   ├── web/
│   │   └── .ai/            # a nested scope (§ Scope model)
│   └── api/
└── packages/
    └── ui/
```

Every member below cites the contract section it exercises. An agent fixing
a bug in `apps/web/` discovers both scopes by walking up
(§ Discovery & precedence) and honors both — the nested one first.

## The root scope: `acme/.ai/`

**`.ai/context.md`** (§ context.md):

```markdown
# acme — Context

A pnpm monorepo: two deployable apps (`apps/web`, a Next.js storefront;
`apps/api`, a Fastify service) sharing `packages/ui` and `packages/config`.
Apps never import from each other — everything shared goes through a
package.

## Landmarks

- `apps/web/` — the storefront; owns all customer-facing UI
- `apps/api/` — the service; owns the database and all external calls
- `packages/ui/` — the shared component library both apps render

## Vocabulary

- **listing** — a product page entry; not the same as **product**, the
  catalog record it renders
```

**`.ai/autonomy.md`** (§ autonomy.md — deltas only; a label with nothing to
add is omitted):

```markdown
# acme — Autonomy

## Ask First

- Before changing any schema under `apps/api/src/db/` — migrations ship on
  their own release train.

## Never

- Never import between `apps/*` — shared code goes through `packages/`.
```

**`.ai/validation.md`** (§ validation.md):

````markdown
# acme — Validation

```bash
pnpm lint          # cheapest full-repo signal; run on any change
pnpm test          # all workspaces; the pre-PR bar
```
````

**`.ai/lessons.md`** (§ lessons.md — entry format per
`templates/lessons.md.template`):

```markdown
# Lessons

<!-- Add lessons below this line -->

## Turbo cache hides stale type errors
**Context**: CI green but local `pnpm build` failing after a types change.
**Problem**: turbo replayed a cached build for packages the change affected.
**Rule**: after editing `packages/config` types, run `pnpm build --force`.
**Applies to**: packages/config, any consumer build.
```

**`.ai/skills/`** (§ skills/ — one directory per skill, open agent-skills
format; harness discovery via the root symlink):

```
.ai/skills/
└── release-checklist/
    └── SKILL.md    # description: "Use when cutting a release..."
```

**`.ai/qa/`** (§ qa/):

```markdown
# checkout-happy-path

**Given** a signed-in user with one listing in the cart
**When** they complete payment with the test card
**Then** the order appears in their history and stock decrements by one
```

**`.ai/product/`** (§ product/ — root scope only): the no-PM fallback tiers,
e.g. `product/projects/checkout-v2.md`, each file shaped by its tier's
template. Present only when no PM is configured; acme uses Linear, so this
directory is absent.

## The nested scope: `acme/apps/web/.ai/`

The storefront team keeps web-specific knowledge next to the web code. The
nested scope holds only what differs from the root — members it omits
(lessons, skills, qa) simply fall through to the root scope's
(§ Discovery & precedence, additive layering):

**`apps/web/.ai/context.md`** (§ context.md):

```markdown
# acme web — Context

The Next.js storefront. Server components by default; client components
only where interaction demands it, and they live next to their route.

## Landmarks

- `src/app/` — routes; one folder per storefront page
- `src/components/` — web-only components; prefer these for web-only UI

## Vocabulary

- **listing** — here, specifically the rendered product page, including
  web-only presentation state (gallery position, variant selection)
```

**`apps/web/.ai/autonomy.md`** (§ autonomy.md — narrowing only):

```markdown
# acme web — Autonomy

## Ask First

- Before adding any client component under `src/app/` — server-first is a
  performance budget, not a preference.
```

**`apps/web/.ai/validation.md`** (§ validation.md):

````markdown
# acme web — Validation

```bash
pnpm --filter web typecheck   # cheapest web-only signal
pnpm --filter web test        # web workspace; the pre-commit bar here
```
````

## The conflict, resolved

Both scopes define **listing** — the root as "a product page entry", the
web scope as "the rendered product page, including web-only presentation
state". For an agent working in `apps/web/src/app/listing/`, that is the
same question answered differently, so **the nearest scope wins**
(§ Discovery & precedence): *listing* means the rendered page. The root
scope's members still apply everywhere they don't collide — its `Never
import between apps/*` rule and its repo-wide `pnpm lint` bar govern the
web work unchanged; layering is additive, and only the genuine collision
resolves nearest-first.
