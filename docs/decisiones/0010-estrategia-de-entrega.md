# ADR 0010 — Delivery strategy

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

Phase 0 set an ambitious scope (multi-policy questions, per-sentence
verification, full traces) and ADR 0008 sets the available time at about
20 hours per week (first recorded as a few hours per week). The order in which the system is built decides when it first becomes
usable and when problems are discovered.

## Alternatives considered

- **End to end first** — a minimal version covering the whole path (read the
  documents, search, answer with a citation), then add layers (per-sentence
  verification, login, traces); something usable early.
- **Component by component, complete** — each part is finished before the next
  one starts; nothing usable until the end.
- **Cut scope now** — reopen phase 0 decisions (e.g. check at the end instead of
  per sentence) to fit less time.

## Decision

**Component by component, complete.** Each component is designed, built and
tested in full before the next one starts.

## Consequences

- The assistant is not usable end to end until the last component is done;
  at about 20 hours per week this is expected to take weeks to a few months.
- Problems that only appear when components work together (e.g. text extracted
  in a form that searching handles badly) are discovered late. To limit this,
  each component must define the exact data it hands to the next one and be
  tested against that contract.
- The evaluation set (ADR 0007) can only measure the full assistant at the end;
  each component needs its own checks in the meantime.
- The order of components must be decided explicitly before building starts.
