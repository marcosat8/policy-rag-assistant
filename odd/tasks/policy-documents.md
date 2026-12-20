# Feature: Acme Logística policy documents (text source)

Write the fact sheet and the text of every policy document (base and `v2`) for the
fictional Spanish company Acme Logística S.A., as decided in ADR 0003–0019.
Producing the actual PDF/Word files is out of scope (later technology decision).

## Specs

- **S1 — Writing process (ADR 0019).** Owner's words: "Un subagente redacta y un
  subagente revisa. Cambia esa decisión si hiciese falta". A writer subagent drafts
  the fact sheet first, then the documents from it; a separate reviewer subagent
  checks both; the owner approves at the end.
- **S2 — Spain (ADR 0019).** Owner's words: "Español de españa. Tiene que ser todo
  de españa. Cambia lo necesario". Documents in Spanish from Spain (no Argentine or
  Latin American usage: no voseo, "ordenador" not "computadora", "móvil" not
  "celular", etc.), amounts in euros, consistent with Spanish labour rules
  (e.g. statutory 30 calendar days / 22 working days of vacation).
- **S3 — Catalogue and codes (ADR 0014, 0015, 0019).** Exactly these documents:
  POL-HR-001 Vacations and leave; POL-HR-002 Remote and hybrid work; POL-HR-003
  Compensation and salary bands (restricted); POL-HR-004 Training and development;
  POL-FIN-001 Expenses and per diems; POL-FIN-001-A Expenses annex — approval limits
  by level (restricted); POL-FIN-002 Business travel (base only); POL-CMP-001 Code
  of conduct; POL-SEC-001 Information security and passwords; POL-SEC-002 AI usage
  (`v2` only); POL-OPS-001 Warehouse health and safety.
- **S4 — Access (ADR 0015, 0018).** General documents never contain restricted data
  (salary bands, approval amounts). A general document may name a restricted
  document and say it is restricted. POL-FIN-001 says approval depends on the
  approver's level but gives no amounts.
- **S5 — Formats and hard cases (ADR 0016).** PDF: POL-HR-001, POL-HR-003,
  POL-CMP-001, POL-SEC-001, POL-OPS-001, POL-SEC-002. Word: POL-HR-002, POL-HR-004,
  POL-FIN-001, POL-FIN-001-A, POL-FIN-002. Required content: tables — salary bands
  (POL-HR-003), vacation days by seniority (POL-HR-001), per diems (POL-FIN-001),
  approval limits (POL-FIN-001-A); numbered procedures — security incident
  reporting (POL-SEC-001), warehouse accident (POL-OPS-001), expense submission
  (POL-FIN-001), training request (POL-HR-004). At least one PDF procedure long
  enough to cross a page break; the fact sheet defines the running header/footer
  text for PDFs.
- **S6 — `v2` scenario (ADR 0017, amended).** Vacation days 22 → 23 working days
  (POL-HR-001); new POL-SEC-002 AI usage (PDF, general); POL-FIN-002 removed and its
  rules absorbed into POL-FIN-001 `v2`; one per diem amount changes in the
  POL-FIN-001 table; salary bands revised in POL-HR-003. Untouched: POL-HR-002,
  POL-FIN-001-A, POL-CMP-001, POL-SEC-001, POL-OPS-001. POL-HR-004 changes only its
  reference (travel → POL-FIN-001 travel section). No `v2` document references
  POL-FIN-002.
- **S7 — Cross-references (ADR 0018).** The base map and `v2` changes in ADR 0018,
  written as name + code + section, e.g. "ver la Política de gastos y dietas
  (POL-FIN-001), sección 4". Every reference points to a section that exists and
  covers the topic.
- **S8 — Question support (ADR 0003, 0007).** Content supports single facts,
  step-by-step procedures and combined questions, including the chain
  POL-HR-004 → POL-FIN-002 → POL-FIN-001 → POL-FIN-001-A ("si viajo a otra provincia
  por un curso, ¿qué me cubren y quién me lo aprueba?"). Documents contain no
  personal employee data.
- **S9 — Fact sheet is the source of truth (ADR 0019).** Every hard fact in the
  documents (days, amounts, limits, bands, steps, section numbers, references,
  `v2` changes, effective dates, versions) appears in the fact sheet, and documents
  match it exactly.

## Tasks

| ID | Specs | Route | Commit |
|----|-------|-------|--------|
| T1 | S1–S9 | writer subagent: `policies/fact-sheet.md` | done; owner commits |
| T2 | S1–S5, S7–S9 | same writer: `policies/base/*.md` (10 documents) | done; owner commits |
| T3 | S1–S2, S6–S9 | same writer: `policies/v2/*.md` (changed and new documents) | done; owner commits |
| T4 | S1–S9 | reviewer subagent (read-only): findings per S# | done: 0 blocking, 8 minor |
| T5 | S1 | writer fixes review findings; owner approves | done: approved by owner-delegated verifier (L6); owner commits |

## Log

- L1 (2026-12-20, owner, answers to the ADR 0019 questions): "Español de españa.
  Tiene que ser todo de españa. Cambia lo necesario" / "Un subagente redacta y un
  subagente revisa. Cambia esa decisión si hiciese falta".
- L2 (2026-12-20, owner, to "¿Lo lanzo?"): "Si".
- L3 (decision, agent): text sources live in `policies/` as Markdown, in Spanish
  (Spain), including the fact sheet (company content, not repository docs). Each
  document starts with a metadata block (code, title, version, effective date,
  access, target format).
- L4 (review, T4): verdict PASS for S1–S8, PARTIAL for S9 (three procedure steps
  worded differently from the fact sheet). 0 blocking, 8 minor findings.
- L5 (fixes, T5): all 8 findings addressed; `policies/v2/README.md` replaced by
  `policies/README.md` (not a policy, never ingested). Rechecked: no Latin
  American words, no leaks in general documents, all 20 references resolve,
  no `v2` reference to POL-FIN-002, base/`v2` diffs show only planned changes.
  Open: OPS-001 §5 page break can only be confirmed when PDFs are produced.
- L6 (owner-delegated verification, Gemini, read-only): PASS for S1–S9, APPROVED with
  0 blocking and 2 minor findings: F1 missing comma in README.md Status (fixed);
  F2 the L5 count is 21 cross-references (14 base + 7 `v2`), not 20 (one `v2`
  reference wraps before "sección"); all 21 resolve. `git status` confirmed the
  verifier modified nothing. Still open: OPS-001 §5 page break (needs PDFs).
