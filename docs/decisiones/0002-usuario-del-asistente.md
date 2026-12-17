# ADR 0002 — Who the assistant's user is

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

Phase 0 (problem framing) starts with the user, because it drives almost every
later decision: which policies the assistant may read (public documents only,
or also internal documents), what questions it receives, and what
"traceability" means (citing a source vs. proving which policy version was in
force).

## Alternatives considered

- **A. Acme employees** — internal HR/policy assistant (vacations, remote work,
  expenses). Full RAG pipeline plus access control: retrieval must be filtered
  by who is asking. Medium difficulty.
- **B. Customers / public** — public policies only (shipping, returns). No
  permissions; stricter tone and higher cost of a wrong public answer. Lowest
  difficulty.
- **C. HR / compliance team** — audit focus: which policy version was in force
  on a date and what changed. Versioning touches ingestion, storage and answers.
  Highest difficulty.
- **A + C** — most complete, but widens scope; rejected to learn one axis well.

## Decision

**A. Acme employees.** The assistant answers employees' questions about company
policies.

## Consequences

- Internal documents are in scope, so a later decision must define
  access control: how users are identified and how retrieval is filtered.
- Policy versioning and audit (option C) are out of scope for now; they may be
  added later as a separate phase through a new ADR.
