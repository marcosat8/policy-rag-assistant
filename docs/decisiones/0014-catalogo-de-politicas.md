# ADR 0014 — Catalogue of Acme Logística policies

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

The policy documents are written for this project (ADR 0012), and writing them
comes before the evaluation set (ADR 0011). The set of policies decides which
questions the assistant can be tested on, so each policy must earn its place by
producing at least one of the cases earlier decisions require:

- single facts and step-by-step procedures (ADR 0003);
- questions that combine several policies (ADR 0003);
- internal documents readable only by an authorised role (ADR 0009);
- `v2` changes: a changed fact, an added policy, a removed policy (ADR 0007,
  ADR 0012).

The project must stay light enough for a personal PC (ADR 0008), so the
catalogue must be large enough for cross-policy questions but small enough to
write and maintain by hand.

## Alternatives considered

Candidate policies, by area:

- **People and HR** — vacations and leave; remote/hybrid work; working hours,
  attendance and overtime; compensation and salary bands; training and
  development; onboarding/offboarding.
- **Money** — expenses and per diems; business travel; purchasing and approval
  limits.
- **Conduct and compliance** — code of conduct; whistleblowing channel;
  harassment and discrimination.
- **Security and technology** — acceptable use of systems and equipment;
  information security and passwords; personal data protection.
- **Logistics-specific** — warehouse health and safety; fleet vehicle use.

Catalogue size:

- **Fewer than 6 policies** — little to write; almost no cross-policy questions.
- **8 to 10 policies** — enough cross-references and procedures; manageable.
- **More than 12 policies** — richest evaluation; much text to write and keep
  consistent.

## Decision

**Acme Logística has nine policies:**

| # | Policy | Main role in the evaluation |
|---|--------|-----------------------------|
| 1 | Vacations and leave | Single facts; `v2` candidate |
| 2 | Remote and hybrid work | Cross-policy (expenses, information security) |
| 3 | Compensation and salary bands | Internal document (salary bands, not individual salaries) |
| 4 | Training and development | Procedure; cross-policy (expenses) |
| 5 | Expenses and per diems | Numbered procedure; hub of cross-references |
| 6 | Business travel | Cross-policy (expenses) |
| 7 | Code of conduct | Cross-policy (gifts, conflicts of interest) |
| 8 | Information security and passwords | Procedure (incident reporting) |
| 9 | Warehouse health and safety | Procedure; gives Acme its logistics identity |

## Consequences

- With only two roles (employee and administrator, ADR 0009), "internal"
  means readable by administrators only. A middle role (for example, a
  manager) would need a new ADR that changes ADR 0009.
- Still open, as separate decisions before writing the documents:
  - which policies are public and which are internal;
  - which policies are PDF and which are Word;
  - the `v2` scenario: which fact changes, which policy is added and which is
    removed (an added policy may come from the rejected candidates above);
  - the cross-references between policies.
- Policy codes (used as document metadata, ADR 0006) are assigned when the
  documents are written.
