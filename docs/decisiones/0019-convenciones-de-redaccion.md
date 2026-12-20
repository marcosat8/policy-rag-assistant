# ADR 0019 — Conventions for writing the policy documents

- Status: Accepted
- Date: 2026-12-20
- Decided by: project owner

## Context

The catalogue, access, formats, `v2` scenario and cross-references are fixed
(ADR 0014–0018). Before the documents are written, three things were open:

- the code scheme, deferred by ADR 0014 and used by citations (ADR 0006) and
  cross-references (ADR 0018);
- the language and country of the documents and questions, never decided;
- who writes and who checks the documents.

A policy code identifies a document and must stay stable across versions; the
version is separate metadata (ADR 0012).

## Alternatives considered

Code scheme:

- **A. Area + number** (`POL-HR-001`, `POL-FIN-001`) — the code tells the
  department; each area numbers independently.
- **B. Sequential number** (`POL-001` … `POL-011`) — simplest; carries no
  meaning.
- **C. Version inside the code** (`POL-FIN-001-v2`) — every new version changes
  the identifier and breaks every reference to it; rejected.

Language and country:

- **Spanish (Argentina)** — first proposal.
- **English** — consistent with the repository, unrealistic for Acme.
- **Spanish documents with some English questions** — tests cross-language
  retrieval, an unwanted extra difficulty.
- **Spanish (Spain)** — chosen by the owner as a custom answer.

Writing process:

- **Agent drafts everything, owner reviews at the end** — fast; heavy review.
- **Fact sheet first** — owner approves every hard fact, then the documents are
  drafted from it.
- **Owner writes some documents** — not the focus of the project (ADR 0001).
- **One subagent drafts and another subagent reviews** — chosen by the owner
  as a custom answer, allowing the process to be adjusted if needed.

## Decision

- **Codes: area + number.** Areas: `HR` (people), `FIN` (finance), `CMP`
  (compliance), `SEC` (security), `OPS` (operations). An annex takes its
  parent's code plus `-A`. **A removed code is never reused.**

  | Code | Document | Version |
  |------|----------|---------|
  | POL-HR-001 | Vacations and leave | base, `v2` |
  | POL-HR-002 | Remote and hybrid work | base |
  | POL-HR-003 | Compensation and salary bands (restricted) | base, `v2` |
  | POL-HR-004 | Training and development | base, `v2` (reference only) |
  | POL-FIN-001 | Expenses and per diems | base, `v2` |
  | POL-FIN-001-A | Expenses — approval limits by level (restricted) | base |
  | POL-FIN-002 | Business travel | base only (removed in `v2`) |
  | POL-CMP-001 | Code of conduct | base |
  | POL-SEC-001 | Information security and passwords | base |
  | POL-SEC-002 | AI usage | `v2` only (new) |
  | POL-OPS-001 | Warehouse health and safety | base |

- **Everything is set in Spain.** Acme Logística S.A. is a Spanish company:
  documents are written in Spanish from Spain, amounts are in euros, and
  policies are consistent with Spanish labour rules (for example, the
  statutory minimum of 30 calendar days of vacation, usually expressed as 22
  working days). Evaluation questions are written in Spanish from Spain. The
  repository, code and ADRs stay in English.
- **Writing process:**
  1. A writer subagent first drafts a **fact sheet** with every hard fact
     (days, amounts, limits, salary bands, procedure steps, section numbers,
     cross-references and every `v2` change), then drafts the documents from
     it.
  2. A separate reviewer subagent checks the fact sheet and the documents
     against ADR 0003–0019: no restricted data in general documents, every
     reference pointing to an existing section, the hard cases present in both
     formats, `v2` changes complete, and no Argentine or non-Spanish usage.
  3. The owner reads the reviewer's findings and approves the result (ADR
     0001). The writer fixes what the review finds before approval.

## Consequences

- Spain changes the vacation fact fixed earlier: 14 → 15 days is below the
  Spanish statutory minimum. The `v2` change becomes **22 → 23 working days**,
  and ADR 0004, 0005, 0007 and 0017 are amended accordingly.
- The approved fact sheet is the source of truth for the evaluation set
  (ADR 0007): every expected answer must be traceable to it.
- Producing the actual PDF and Word files is a later step and needs tools;
  that technology choice is a separate decision. The documents are first
  written as text.
- Spanish legal context can be referenced where natural (e.g. remote work
  compensation, occupational risk prevention, data protection), but the
  documents are fictional company policies, not legal advice.
