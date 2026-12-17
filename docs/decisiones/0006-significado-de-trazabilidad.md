# ADR 0006 — What "traceability" means

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

Traceability means being able to answer "where did this answer come from?".
Two audiences ask it: the employee reading an answer, and Acme when something
goes wrong and it must reconstruct what the assistant said and why. Employee
questions can reveal personal matters (e.g. sick leave), so recording them is
useful for audits but means storing personal data.

## Alternatives considered

What the employee sees for each citation:

- **Link to the policy only** — simple; the employee must find the paragraph.
- **Link and quoted fragment** — verifiable at a glance.
- **Link, quoted fragment, and policy version and effective date** — adds the
  policy code, version and effective date (stored as document metadata) and
  the date the data was last updated (ADR 0004).

What the system records per question:

- **Nothing** — maximum privacy; impossible to audit or measure quality.
- **Technical trace without the question** — fragments used, rejected sentences
  and data version, but not the question text or who asked; partial audit.
- **Full trace with a retention period** — question, answer, fragments,
  verification results and data version, deleted after a set period, with
  restricted access.
- **Full trace kept forever** — complete audit; accumulates personal data
  without limit.

## Decision

- **Each citation shows the link, the quoted fragment, and the policy's code,
  version and effective date**, plus the date the data was last updated.
- **Every question is recorded as a full trace** (question, answer, fragments
  used, per-sentence verification results, data version), **with restricted
  access and deletion after a retention period**.

## Consequences

- Policy code, version and effective date must be captured as data from each
  policy, not only its text.
- The per-sentence verification of ADR 0005 must produce results that can be
  stored in the trace.
- The retention period and who may read traces are open questions for the
  constraints phase; traces contain personal data and are treated as such.
