# ADR 0011 — Component build order

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

ADR 0010 builds the assistant component by component, each one complete before
the next. Components depend on each other (ingestion → storage and search →
generation → verification → interface, with access and traces across them);
only the evaluation set depends on nothing but the policy documents, which do
not exist yet and are written first as a preparation step. The order decides
which risk is faced first.

## Alternatives considered

- **Evaluation first, then the data flow** — every later component can be
  measured as soon as it exists; slow, non-AI start.
- **Data flow, evaluation last** — easiest to follow; answer quality is only
  known at the end.
- **Hardest first (per-sentence verification)** — resolves the biggest
  unknown early, using hand-written inputs; starts with the most complex part.
- **Interface first with fake answers** — visible early; conflicts with
  finishing each component before the next.

## Decision

**Evaluation first, then the data flow:**

1. Evaluation set
2. Ingestion
3. Storage and search
4. Generation with citations
5. Verification
6. Traces and access
7. Interface

## Consequences

- The evaluation set must record, for each question, the expected source
  fragment as well as the expected answer, so search can be measured before
  generation exists.
- Although traces and access come sixth, ingestion must already capture which
  area (public or internal) each fragment belongs to, because search must
  filter by role.
- Each component is measured against the evaluation set as soon as it is
  built, which limits the late-integration risk recorded in ADR 0010.
