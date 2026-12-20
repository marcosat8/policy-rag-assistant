# ADR 0015 — Which policy documents are restricted

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

All nine policies (ADR 0014) are internal to Acme; none is published to
customers. The open question is who may read each one inside the company. ADR
0009 defines two roles, so each document is either:

- **general** — readable by every employee (and by administrators); or
- **restricted** — readable by administrators only.

The main risk of an internal assistant is leaking information: answering an
employee with content from a document that employee may not read. The
evaluation set (ADR 0007) can only test that risk if some documents are
restricted and employees ask questions that touch them.

Rules employees must follow (security, conduct, warehouse safety) cannot be
hidden from them, or they could not follow them. What companies usually
restrict is sensitive information about others (salaries) and information for
those who manage (internal protocols, approval limits).

The simulated repository applies permissions per document, as SharePoint does,
not per paragraph (ADR 0012). A restricted part of a topic therefore lives in a
separate document.

## Alternatives considered

- **A. Only Compensation is restricted** (1 of 9) — simplest and realistic; few
  leak cases, all on the same topic.
- **B. Compensation plus a restricted annex of a general policy** (10
  documents) — tests the hardest leak case: one topic with a visible part and a
  hidden part. Candidate annexes: expense approval limits by level, or an
  internal information-security incident response protocol.
- **C. Several whole policies restricted** (e.g. information security, code of
  conduct) — many leak cases, but unrealistic: employees could not read rules
  they must follow.

## Decision

**B, with the annex on expenses.** Acme has ten policy documents:

| # | Document | Access |
|---|----------|--------|
| 1 | Vacations and leave | General |
| 2 | Remote and hybrid work | General |
| 3 | Compensation and salary bands | Restricted |
| 4 | Training and development | General |
| 5 | Expenses and per diems | General |
| 5a | Expenses — approval limits by level (annex) | Restricted |
| 6 | Business travel | General |
| 7 | Code of conduct | General |
| 8 | Information security and passwords | General |
| 9 | Warehouse health and safety | General |

The annex goes with expenses because the expenses policy is the hub of most
cross-policy questions (ADR 0014), so the restricted annex appears naturally in
combined questions such as "if I travel for a training course, who approves
the expense?".

## Consequences

- The general expenses policy explains how employees submit expenses and may
  say that approval depends on the approver's level, but must not contain the
  approval amounts; those live only in the annex.
- The evaluation set must include questions from employees that touch the
  restricted documents (salary bands, approval amounts), both alone and
  combined with general policies. The expected behaviour is to answer only from
  general documents and not reveal restricted content.
- The same questions asked by an administrator must be answered from the
  restricted documents, with citations.
- This refines the catalogue in ADR 0014: the expenses policy becomes two
  documents (general policy plus restricted annex).
