# ADR 0004 — What "real time" means

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner
- Amended: 2026-12-20 — vacation example adapted to Spain (ADR 0019); first
  recorded as 14 to 15 days.

## Context

The project goal says the assistant "answers in real time". That phrase covers
two independent properties that are designed differently:

1. **Data freshness** — how long until a policy change in the document
   repository is reflected in answers (e.g. vacation days going from 22 to 23 working days
   in a new version of the documents, the `v2` scenario).
2. **Response speed** — how long an employee waits between asking and reading
   the answer.

Company policies change rarely (a few times a year), but answering from an
outdated policy is costly because employees act on it.

## Alternatives considered

Freshness:

- **Instant (query the repository on every question)** — always current, but
  slow, depends on the repository being available, and hard to search every
  document at question time.
- **Minutes (check for changes every few minutes)** — near-live; requires
  efficient change detection.
- **Daily, plus manual trigger** — up to 24 h delay; simple; the date of the
  data can be shown to the user.
- **Manual only** — simplest, but goes stale if nobody remembers to update.

Response speed:

- **Progressive text** — words appear as they are generated; the first one in
  seconds even if the full answer takes longer.
- **Full answer in under ~5 s** — demands a very fast model or an external API.
- **Up to ~30 s** — noticeable wait; leaves room to check the answer first.
- **Minutes** — ticket-like experience, not a chat.

## Decision

- **Freshness: daily update plus a manual trigger.** The repository is
  checked once a day for changed documents, an administrator can force an
  update at any time, and every answer shows when its data was last updated.
- **Response speed: progressive text.** The answer is shown as it is generated,
  with the first words appearing within seconds.

## Consequences

- Answers may be up to 24 h behind the repository; showing the data date makes
  that delay visible instead of hidden.
- Two ways of starting an update are needed: a daily schedule and a manual
  action restricted to administrators (who an administrator is becomes part of
  the access-control decision from ADR 0002).
- Progressive text shapes the interface: the answer must be displayable before
  it is complete. How this combines with anti-hallucination checks (which may
  need the full answer) is part of the anti-hallucination decision.
