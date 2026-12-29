# Agent Department Template

A practical operating model for running AI agents like a small company: one dispatcher, specialised department agents, and a shared task board — with verification before anything reaches a customer.

This is the public template behind **DeployDept 部署部**, which helps SMEs hand their most repetitive work (enquiry replies, booking follow-up, content, admin) to agent departments. More at [deploydept.pages.dev](https://deploydept.pages.dev).

## The model

```
Owner
  │
  ▼
Dispatcher / Manager agent ── dispatches, verifies, reports
  │
  ├── Department agent A (e.g. customer service & booking)
  ├── Department agent B (e.g. content & follow-up)
  └── Department agent C (e.g. admin & accounting)
  │
  ▼
Shared task board ── every task a card, with status and timestamps
```

### Roles

- **Owner** — sets goals, approves exceptions (spending, external sends, price promises). Does not maintain the board.
- **Dispatcher** — breaks goals into tasks, routes them by type, verifies deliverables, rejects substandard work, and sends the owner one combined briefing.
- **Department agents** — each owns one function with a written brief: role, current state, red lines, and what "done" looks like.

### Task board flow

`待認領 (unclaimed) → 進行中 (in progress) → 待驗收 (awaiting verification) → 完成 (done)`, with `blocked` available at any stage. Every card records department, priority, due date, exception/approval flag, and claim/submit/verify timestamps — so the owner can audit who did what, when.

### Red lines (the selling point)

Agents prepare; humans approve. External sending, price promises, refunds, and medical/financial advice always require owner approval of the exact text. That constraint is what makes the system safe to deploy in a real business.

## What's inside

- `docs/sop.md` — the standard operating procedure: dispatch rules, verification, exception handling, escalation.
- `templates/department-brief.md` — copy-paste brief for setting up a new department agent.
- `templates/task-card.md` — the task card schema.

## Getting started

1. List the most repetitive work in the business (the audit comes first — don't automate what isn't repetitive).
2. Group it into 2–4 departments. Write a brief for each from the template.
3. Stand up a shared task board (any kanban tool works) with the status flow above.
4. Run in shadow mode first: agents draft, humans send. Compare, then go live.
