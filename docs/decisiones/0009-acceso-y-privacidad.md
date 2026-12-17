# ADR 0009 — Access control and trace privacy

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

ADR 0002 puts internal documents in scope, ADR 0004 adds an
administrator who can force updates, and ADR 0006 records full traces with
restricted access and a retention period. Who is who, who reads traces, and
for how long they are kept were left open.

## Alternatives considered

Identifying users:

- **Simulated users with a login** — a few test users (employee,
  administrator); shows access control without external services.
- **Corporate login (Google, Microsoft)** — what a real company would use;
  significant setup.
- **No login, role selector** — minimal effort; protects nothing.

Who reads traces:

- **Administrators only** — one privileged role.
- **A separate audit role** — least privilege; one more role.
- **Nobody through the interface** — traces read only from storage.

Retention:

- **30 days** — most privacy-friendly; little history.
- **90 days** — usual balance between audit and privacy.
- **1 year** — long history; much personal data accumulated.

## Decision

- **Simulated users with a login**: a small set of test users with two roles,
  employee and administrator. In a real company this would be replaced by the
  corporate login.
- **Only administrators read traces.** Administrators also force updates
  (ADR 0004).
- **Traces are deleted after 90 days.**

## Consequences

- Retrieval and answers must respect the role: internal documents are only
  used for users allowed to see them.
- Test users and their credentials are fixtures for development and must never
  be real credentials or committed secrets.
- Deleting traces after 90 days must happen automatically, not by hand.
- One role holds both administration and audit; separating them is a possible
  later improvement.
