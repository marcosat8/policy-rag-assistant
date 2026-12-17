# ADR 0003 — Question types the assistant must answer

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

With employees as users (ADR 0002), the kind of questions drives retrieval and
generation difficulty: finding one fact, returning a full procedure, or
combining several policies are different problems. Some questions cannot be
answered from policies at all.

## Alternatives considered

- **Single fact from one policy** — "How many vacation days do I get per
  year?" One chunk answers it. Low difficulty.
- **Step-by-step procedures** — "How do I request an expense refund?" The whole
  sequence must be returned intact; chunking must not split it. Medium.
- **Combining several policies** — "If I work remotely from another province,
  which expenses are covered?" Needs chunks from 2+ documents and reasoning
  across them; higher hallucination risk, each part must be cited. High.
- **Personal cases** — "How many days do I have left?" Needs employee data that
  policies do not contain (HR system integration). Outside RAG.

## Decision

The assistant answers **single facts, step-by-step procedures and questions
that combine several policies**. Personal-case questions are out of scope.

## Consequences

- Chunking must keep procedures whole (decided later, in the technology phase).
- Retrieval must be able to return chunks from several documents, and answers
  must cite every source they combine.
- Personal-case questions are not answered from policies; how the assistant
  handles them (abstain and redirect to HR, or otherwise) is part of the
  anti-hallucination decision.
