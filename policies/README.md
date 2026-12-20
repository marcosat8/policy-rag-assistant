# Acme Logística policy sources

> **This README is not a policy and must never be ingested.** Only files named
> `POL-*.md` are policy documents. Ingestion must read `POL-*.md` files only.

Text sources for the fictional Acme Logística S.A. policy documents (ADR 0012–0019),
written in Spanish from Spain. Producing the PDF and Word files is a later step.

## Layout

| Path | Content |
|------|---------|
| `fact-sheet.md` | Source of truth for every hard fact (days, amounts, limits, bands, steps, sections, references, versions, dates, `v2` changes). Not a policy; never ingested. |
| `base/POL-*.md` | The 10 documents of the base version, effective 1 February 2026. |
| `v2/POL-*.md` | Only the documents that are new or changed in `v2`, effective 1 January 2027. Each is a complete document, not a diff. |

The full `v2` set has 10 documents: the files in `v2/` plus the base documents that
carry over unchanged.

## `v2` changes (files in `v2/`)

| Code | Version | Change |
|------|---------|--------|
| POL-HR-001 | 2.0 | Vacation days 22 → 23 working days; seniority totals 23/24/25 |
| POL-HR-003 | 2.0 | Salary bands revised (restricted document) |
| POL-HR-004 | 1.1 | Travel reference now points to POL-FIN-001, section 8 |
| POL-FIN-001 | 2.0 | Full domestic per diem 45,00 € → 50,00 €; new section 8 (business travel); closing section renumbered 8 → 9 |
| POL-SEC-002 | 1.0 | New AI usage policy (general, PDF) |

## Carried over unchanged from `base/`

| Code | Version | Effective |
|------|---------|-----------|
| POL-HR-002 | 1.0 | 1 February 2026 |
| POL-FIN-001-A | 1.0 | 1 February 2026 |
| POL-CMP-001 | 1.0 | 1 February 2026 |
| POL-SEC-001 | 1.0 | 1 February 2026 |
| POL-OPS-001 | 1.0 | 1 February 2026 |

## Removed in `v2`

POL-FIN-002 (Business travel) is withdrawn on 1 January 2027 and is not part of `v2`.
Its rules now live in POL-FIN-001, section 8. The code is never reused.
