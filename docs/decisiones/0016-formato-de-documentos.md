# ADR 0016 — Format of each policy document

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

Policy documents are PDF and Word files (ADR 0012), and reading both formats
is part of the ingestion component. The ten documents are fixed by ADR 0014 and
ADR 0015.

The two formats are not equally easy to read by a program:

- **Word (.docx)** stores structure explicitly: headings, numbered lists and
  tables are marked as such.
- **PDF** stores mostly where each character sits on the page. Headings, lists
  and tables must be reconstructed; tables can come out as mixed text, page
  breaks can split a procedure, and headers and footers can leak into the body.

Every hard case (tables, numbered procedures, restricted documents) must appear
in both formats; otherwise a reading defect in one format is never exercised by
the evaluation set (ADR 0007).

## Alternatives considered

Distribution of formats:

- **A. By the nature of the document** — formal, approved policies as PDF;
  operational policies that change often as Word. Realistic, and each format
  ends up with a restricted document, tables and procedures.
- **B. Hard content in PDF** — tables and restricted documents in PDF, simple
  content in Word. Stresses the PDF reader but leaves the Word reader barely
  tested; artificial.
- **C. Every document in both formats** — best coverage, but duplicate sources
  with the same text force a decision on which one to cite.

Scanned PDFs:

- **Digital PDFs only** — selectable text; no OCR.
- **Include a scanned PDF** — realistic (an old signed policy), but adds OCR,
  weight (ADR 0008) and recognition errors unrelated to the project's goals.

## Decision

**A. Formats follow the nature of each document**, and **only digital PDFs**
are used (no scanned documents, no OCR).

| # | Document | Access (ADR 0015) | Format |
|---|----------|-------------------|--------|
| 1 | Vacations and leave | General | PDF |
| 2 | Remote and hybrid work | General | Word |
| 3 | Compensation and salary bands | Restricted | PDF |
| 4 | Training and development | General | Word |
| 5 | Expenses and per diems | General | Word |
| 5a | Expenses — approval limits by level (annex) | Restricted | Word |
| 6 | Business travel | General | Word |
| 7 | Code of conduct | General | PDF |
| 8 | Information security and passwords | General | PDF |
| 9 | Warehouse health and safety | General | PDF |

Coverage per format:

| Hard case | PDF | Word |
|-----------|-----|------|
| Restricted document | Compensation | Expenses annex |
| Table | Salary bands; vacation days by seniority | Per diems; approval limits |
| Numbered procedure | Security incident reporting; warehouse accident | Expense submission; training request |

## Consequences

- When the documents are written, the tables and procedures listed above must
  actually be present in their documents, so both readers are exercised.
- At least one PDF procedure should be long enough to cross a page break, and
  PDFs should carry a running header or footer, so the reader's handling of
  both is tested.
- The ingestion component needs a reader for digital PDFs and one for .docx;
  no OCR dependency.
- Cross-policy questions naturally mix formats (e.g. remote work in Word with
  information security in PDF).
- The `v2` scenario (still open) must change documents in both formats
  (ADR 0012).
