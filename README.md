# Policy RAG assistant

Goal: an internal assistant that answers employees' questions about company
policies. It ingests the policies from a document repository and answers in real
time with anti-hallucination control and traceability.

The company is fictional (Acme Logística S.A.). Its policies live in a simulated
document-management API, in the style of SharePoint, that serves PDF and Word
documents with metadata, permissions and versions.

## How this project is built

The project is decision-driven: every design decision is recorded as an ADR in
[`docs/decisiones/`](docs/decisiones/), from the problem definition to the
technology choices. Components are built one at a time, in the order set by
ADR 0011.

## Status

Problem definition, constraints, the environment manager, the policy
catalogue, which policies are restricted, their formats, the `v2` scenario,
the cross-references, the writing conventions, how the PDF and Word files
are generated and where they are written are decided (ADR 0001–0021). The text of the policy documents
(base and `v2`) and their fact sheet are written in [`policies/`](policies/).
Next: producing the PDF and Word files and the simulated repository, then the
evaluation set.

## Requirements

- [uv](https://docs.astral.sh/uv/) (Python 3.12 is pinned in `.python-version`)

```bash
uv sync
```
