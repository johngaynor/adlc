# Issue example

A filled copy of [`template.md`](template.md) — the shape every `/adlc:issue`
run produces, whether it lands as a Linear issue or as
`.ai/product/issues/resolve-relative-date-phrases.md`.

````markdown
---
status: Backlog
labels:
  - chatbot
project: Metric chatbot
milestone: Answers single-day lookups
---

# Resolve relative date phrases

Build the tool that resolves relative date phrases ("last Friday") into
concrete dates, so the chatbot can turn date-anchored questions into metric
queries.

>>> ### Notes
- Problem: the metric query tools take ISO dates, but athletes ask in natural
  language ("last Friday", "this week").
- Motivation: blocks the "Answers single-day lookups" milestone — no
  date-anchored question can be answered without it.
- Success: asked "last Friday" on 2026-08-04, the tool returns 2026-07-31;
  ambiguous phrases ("the weekend") return a clarifying question, not a
  guess.
>>>
````

Why this clears the template's bars:

- **Name** is one task-sized change — one agent could spec → plan → PR this
  resolver; it is neither a project ("Improve the chatbot") nor a label
  ("chatbot work").
- **Metadata** carries the standard path: parented to its project, filed into
  the phase it unblocks, `Backlog` at creation.
- **Top section only** — the preamble says what and why at a glance; the Notes
  carry problem, motivation, and observable success criteria, with no word on
  how the resolver works. The *how* arrives when `/adlc:spec` writes
  `# Specification` onto this same card.
