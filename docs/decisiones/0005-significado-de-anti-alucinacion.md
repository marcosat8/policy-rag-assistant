# ADR 0005 — What "anti-hallucination" means

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner
- Amended: 2026-12-20 — vacation example adapted to Spain (ADR 0019); first
  recorded as 20 vs. 14 days.

## Context

A language model hallucinates when it states something confidently that no
source supports. In a policy assistant this means inventing a rule (e.g. "you
get 30 working days of vacation" when the policy says 22). Hallucination cannot be
eliminated, only reduced and made visible. Three behaviours had to be decided:
what happens without enough information, how strictly answers must be backed,
and when the check happens given progressive text (ADR 0004).

## Alternatives considered

Without enough information:

- **Abstain and redirect to HR** — minimal invention risk; sometimes fails to
  answer when the answer exists (false negative).
- **Answer the partial part and warn** — more useful; the boundary between
  known and unknown must stay clear.
- **Always answer with general knowledge** — exactly what anti-hallucination
  tries to prevent.

Backing of answers:

- **Every claim cited** — each statement comes from a policy fragment and is
  cited.
- **Policy-based answer, sources listed at the end** — simpler; an invented
  sentence is harder to spot.
- **General knowledge allowed if marked** — richer; employees may confuse
  general rules with Acme policy.

When to check, given progressive text:

- **Check before showing** — never shows unchecked text; longer wait.
- **Show, then check at the end** — fluid; an unbacked sentence may be visible
  for a few seconds before it is flagged.
- **Check sentence by sentence** — fluid and safe; most complex to build.

## Decision

- **Without enough information, the assistant abstains** with a message such as
  "I did not find this in the current policies; please ask HR". This also
  covers personal-case questions excluded in ADR 0003.
- **Every claim is cited**: each statement in an answer must come from a policy
  fragment and reference it.
- **Each sentence is checked before it is shown**: the answer still appears
  progressively, one verified sentence at a time.

## Consequences

- The assistant needs a way to decide that evidence is insufficient; some
  answerable questions will be refused, and that rate must be measured.
- Answers carry citations per claim, which shapes both generation and the
  interface.
- Sentence-level checking adds a small delay per sentence and is the most
  complex option; its cost and feasibility on the chosen hardware will weigh on
  the technology decisions.
- An unbacked sentence is never shown; what replaces it (removal, abstention
  message) is decided during design.
