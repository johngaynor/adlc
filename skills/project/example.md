---
state: Planned
targetDate: 2026-04-01
summary: Athletes get a chat surface that answers questions about their own daily metrics — the first conversational way to explore data that today only lives in fixed dashboards.
initiative: Athlete can ask the app questions about their own data
resources:
  - https://www.figma.com/physiq/daily-metrics-chatbot-flows
---

# Athlete Q&A: Daily-metrics chatbot

> Athletes can ask free-form questions about their own daily metrics in chat and get correct, conversational answers.

## Problem

Athletes can only read their data through fixed dashboards — any question without a pre-built screen goes unanswered. The initiative's outcome ("athlete can ask the app questions about their own data") has no surface yet: there is no chat UI and nothing that can turn a question into a query over an athlete's metrics.

## Requirements

- Athletes can ask free-form questions about their own daily metrics in a chat interface.
- Answers cover single-day lookups ("what was my sleep Tuesday?") as well as ranges and trends ("how has my weight moved this month?").
- Answers draw only on the asking athlete's own data — never another user's.
- Questions the system can't answer get an honest "I can't answer that," not a guess.

## User flows

- **Ask a question:** athlete opens the chat tab → types "what was my average sleep last week?" → sees a thinking indicator → gets a conversational answer containing the number.
- **Follow up:** athlete replies "and the week before?" → gets an answer that carries the previous question's context.

## Out of scope

- Coach-facing access to athlete data — a later project under the same initiative.
- Data beyond daily metrics (workouts, nutrition) — the query tools should extend, but this project ships metrics only.
- Proactive insights or notifications — the chatbot only answers what it is asked.

## Success criteria

- An athlete can ask about any daily metric visible on their dashboard and get a correct answer.
- Range and trend questions over the athlete's own history come back correct.
- No query ever returns another athlete's data.

## Delivery

- **Mode:** feature branch — the chatbot is visible in the app shell the moment any of it ships, so intermediate states aren't prod-safe.
- **Branch:** `feat/athlete-metrics-chatbot`
- **User testing:** two weeks with the five pilot athletes before the branch merges; graduates when all five have asked at least one range question without a wrong answer.
