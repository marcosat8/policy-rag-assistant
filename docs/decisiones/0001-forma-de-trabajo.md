# ADR 0001 — Way of working

- Status: Accepted
- Date: 2026-12-17
- Decided by: project owner

## Context

This project is built with an AI coding agent. The goal is not only a working
system but to understand how such a system is designed: the value lies in the
decisions and their rationale, not just in the code. Without an explicit
process, the agent tends to make architecture and technology choices on its
own, and the reasoning behind them is lost.

## Decision

1. **Process.** For every decision the agent states the problem and presents
   2–4 alternatives with trade-offs and a non-binding recommendation; the owner
   discusses and decides.
2. **Order.** Decisions flow from problem → constraints → technology. No
   technology is chosen before the problem and constraints that justify it.
3. **Record.** One ADR per decision in `docs/decisiones/`, numbered
   sequentially (context, alternatives, decision, consequences).
4. **Code authorship.** Mixed: the agent writes scaffolding and boilerplate; the
   owner writes the key logic with guidance.

## Alternatives considered

- Agent decides and implements everything: rejected, the owner would not own
  or understand the design.
- Single decision log / no written record: rejected, ADRs keep each rationale
  findable and reviewable.
- Agent writes all code / owner writes all code: rejected in favour of mixed.

## Consequences

- Every architecture and technology choice must be decided explicitly and
  recorded before it is implemented.
- The `docs/decisiones/` folder documents how the system was designed and why.
