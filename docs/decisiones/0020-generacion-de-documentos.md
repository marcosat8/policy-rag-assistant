# ADR 0020 — How the PDF and Word files are generated

- Status: Accepted
- Date: 2026-12-25
- Decided by: project owner

## Context

The text of every policy document (base and `v2`) is written as Markdown in
`policies/` (ADR 0019), but the assistant ingests PDF and Word files
(ADR 0012, ADR 0016). The files must therefore be produced from the Markdown
sources, and the result must satisfy the requirements already decided:

- Real tables in both formats (salary bands, vacation days, per diems,
  approval limits — ADR 0016).
- PDFs carry the running header and footer text defined in the fact sheet
  (`policies/fact-sheet.md`, §1.4).
- At least one PDF procedure crosses a page break (POL-OPS-001 §5).
- Digital PDFs only, no scanned documents (ADR 0016).
- The whole set (base and `v2`) is regenerable with one command, so the
  Markdown stays the single source of truth.

Pandoc 3.9 is already installed on the owner's machine. The project uses
Python 3.12 managed with uv (ADR 0013).

## Alternatives considered

- **1. Pandoc for everything** — excellent Markdown → Word conversion. PDF
  needs an extra engine (LaTeX or an HTML engine), and running headers,
  footers and page layout are harder to control.
- **2. Everything in Python** — `python-docx` for Word and `weasyprint` or
  `reportlab` for PDF. Full control, but Markdown → Word must be written by
  hand (headings, numbered lists, tables).
- **3. Mixed** — Pandoc for Word; Markdown → HTML plus a print stylesheet
  rendered by `weasyprint` for PDF. Each format uses the tool that handles it
  best; print CSS covers running headers and footers and page breaks.

## Decision

**3. Mixed generation**: Word files are produced with Pandoc, and PDF files
are produced from HTML with a print stylesheet rendered by `weasyprint`.
A single command regenerates every file from `policies/`.

## Consequences

- The project gains `weasyprint` (and a Markdown → HTML step) as a
  dependency of the document generator, managed with uv; Pandoc remains an
  external tool the generator requires.
- `weasyprint` on Windows needs the GTK/Pango libraries. If they cannot be
  installed, the fallback for PDF is `reportlab`, recorded in a new ADR.
- The print stylesheet must render the fact sheet's header and footer text
  and let POL-OPS-001 §5 cross a page break; this is checked on the generated
  PDF, closing the item left open in the policy-documents feature.
- Where the generated files live and how the simulated repository exposes
  them is decided with the simulated repository, not here.
