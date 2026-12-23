# ADR 0017 — The `v2` scenario

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner
- Amended: 2026-12-20 — vacation figures adapted to Spain (ADR 0019); first
  recorded as 14 to 15 days. Also amended: Training and development is not
  untouched; its travel reference changes in `v2` (ADR 0018).

## Context

The `v2` scenario is a new version of the documents in the repository
(ADR 0012), used to measure change detection (ADR 0007): after the update,
answers must reflect the new facts and never cite a removed policy.

Part of it was already fixed by ADR 0007:

- a changed fact: vacation days go from 22 to 23 working days (Vacations and leave, PDF);
- an added policy: a new AI usage policy.

Still open were which policy is removed, the format of the AI policy, and any
extra changes. ADR 0012 also requires `v2` changes in both formats, and the
fixed part only touches PDF.

## Alternatives considered

Removed policy:

- **A. Business travel is absorbed into Expenses** (both Word) — the travel
  rules move into Expenses `v2`. The answer stays the same but its source
  changes, so citing the removed policy is an error even with the right fact.
- **B. Training is discontinued** (Word) — simplest; tests abstention after the
  update.
- **C. Remote work is removed** (Word) — tests abstention, but Information
  security refers to remote work and would need updating too.

Format of the AI usage policy:

- **PDF** — a formal, approved policy, consistent with ADR 0016.
- **Word** — treats it as an operational policy.

Extra changes (any combination):

- **Per diem amount** — a change inside a table in a Word document (Expenses).
- **Salary band revision** — a change in a restricted PDF document
  (Compensation).
- **None**.

## Decision

The `v2` scenario contains these changes:

| # | Change | Document | Format | Access |
|---|--------|----------|--------|--------|
| 1 | Vacation days change from 22 to 23 working days | Vacations and leave | PDF | General |
| 2 | New AI usage policy is added | AI usage (new) | PDF | General |
| 3 | Business travel is removed; its rules move into Expenses | Business travel → Expenses and per diems | Word | General |
| 4 | A per diem amount changes in the per diem table | Expenses and per diems | Word | General |
| 5 | Salary bands are revised | Compensation and salary bands | PDF | Restricted |

Documents untouched by `v2`: Remote and hybrid work, Expenses annex (5a), Code of conduct, Information security, Warehouse health
and safety.

## Consequences

- `v2` has ten documents: Business travel leaves and AI usage arrives.
- Expenses `v2` carries both the absorbed travel rules and the new per diem
  amount; it must not cite or depend on the removed travel policy.
- Any other document that refers to Business travel in the base version must
  refer to Expenses in `v2` (settled with the cross-references).
- The evaluation set needs `v2` questions for every change:
  - the new vacation days and the new per diem amount (changed facts, one in a
    PDF text, one in a Word table);
  - AI usage questions, which must be abstentions before `v2` and answered
    after it;
  - travel questions, answered before `v2` citing Business travel and after
    `v2` citing Expenses, never Business travel;
  - salary band questions: administrators get the revised bands; employees get
    neither the old nor the new ones.
- The repository must keep version history for each document (ADR 0012), so
  removal and replacement are visible to the daily update (ADR 0004).
- The per diem table and the salary band table are what change, so table
  reading is tested across a version change in both formats.
