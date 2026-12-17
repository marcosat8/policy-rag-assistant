# ADR 0012 — Source of the policies: a simulated document repository

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

The assistant answers Acme employees' questions about company policies
(ADR 0002), including internal policies that only some roles may read
(ADR 0009). Where those policies are stored decides how they are ingested and
which metadata, permissions and versions are available.

In real companies, internal HR policies live in document management systems
(SharePoint, Google Drive, Confluence) that offer an API, and an internal
assistant reads them through a connector. Web scraping is mostly used for
sources without an API or for public, third-party content.

## Alternatives considered

Source of the policies:

- **Company website (public site plus an intranet with login), ingested by web
  scraping** — realistic for intranets without an API; access control and
  metadata must be reconstructed from pages.
- **Document repository** — the most realistic for an internal assistant;
  ingestion is a connector to the repository's API.
- **Mixed (intranet website plus documents)** — most complete; most work.

Form of the repository:

- **Local folder of files** — simplest; no API, permissions or versions.
- **Simulated document-management API (SharePoint-like)** — a small local
  server that lists documents, exposes metadata, permissions and versions, and
  serves downloads.
- **Real service (Google Drive or SharePoint)** — most real; setup, credentials,
  internet dependency, harder tests.

Document formats:

- **PDF and Word** / **PDF only** / **PDF, Word and wiki pages**.

## Decision

- **The policies come from a document repository.** Ingestion is a connector
  to the repository's API.
- **The repository is a simulated document-management API**, in the style of
  SharePoint, running locally: it lists documents and exposes their metadata
  (code, version, effective date), permissions (which role may read each
  document) and versions, and serves the files.
- **Documents are PDF and Word files.**
- **The policy documents are written specifically for this project**, designed
  from the start for ADR 0002–0011.

## Consequences

- Earlier decisions apply to documents as follows:
  - ADR 0004: the daily update asks the repository which documents changed.
  - ADR 0006: code, version and effective date come from document metadata.
  - ADR 0007: the `v2` scenario is a new version of documents in the
    repository (a changed fact, an added policy, a removed policy).
  - ADR 0009: the repository's permissions say which role can read each
    document; internal documents are only readable by authorised roles.
- The evaluation set (first component, ADR 0011) needs the policy documents to
  exist. Writing them therefore comes before it, as a preparation step.
- The documents must include numbered step-by-step procedures, references
  between policies, internal policies (e.g. a compensation policy with salary
  bands, not individual salaries), and `v2` changes across both formats.
- Reading PDF and Word files is part of the ingestion component.
