# ADR 0018 — Cross-references between policies

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

A cross-reference is a passage in one policy that points to another, such as
"internet costs of remote work are claimed under the Expenses policy". They
carry three earlier decisions:

- questions that combine several policies (ADR 0003) only have a complete
  answer if the policies are actually connected;
- a general policy pointing to the restricted annex (ADR 0015) is where the
  assistant could be tempted to reveal restricted content;
- in `v2`, references to Business travel must point to Expenses (ADR 0017).

Three questions were open: how connected the policies are, how a reference is
written, and whether a general policy may mention a restricted document.

## Alternatives considered

Density:

- **A. Minimal (~5 references)** — only what a few combined questions need;
  several policies stay isolated.
- **B. Expenses as hub (~10 references)** — every policy connects to at least
  one other, and most paths meet at Expenses.
- **C. Dense (2–3 references per policy)** — most realistic; heavy to keep
  consistent through `v2`.

Reference style:

- **By name** — "see the Expenses policy"; natural but imprecise.
- **By name, code and section** — "see the Expenses policy (POL-FIN-003),
  section 4"; precise, traceable to a section (ADR 0006), and followable by the
  assistant.

Mentioning restricted documents from general ones:

- **Yes, without content** — the general policy names the restricted document
  and says it is restricted, never its data. The assistant can give a useful
  answer ("this is defined in an annex you cannot access; ask your manager").
- **No** — smaller leak surface; employees get no pointer at all.

## Decision

- **B. Expenses as hub**, with this map:

  Base version:

  | From | To | Reason |
  |------|----|--------|
  | Remote and hybrid work | Expenses and per diems | Internet and equipment reimbursement |
  | Remote and hybrid work | Information security | VPN; working from public Wi-Fi |
  | Training and development | Expenses and per diems | Claiming course fees |
  | Training and development | Business travel | Travelling to a course |
  | Business travel | Expenses and per diems | Per diems and claiming trip costs |
  | Expenses and per diems | Expenses annex 5a (restricted) | Who approves, by amount |
  | Code of conduct | Expenses and per diems | Gifts and meals with suppliers |
  | Information security | Code of conduct | Sanctions for breaches |
  | Warehouse health and safety | Vacations and leave | Leave after a work accident |
  | Compensation (restricted) | Training and development | Training counts toward level promotion |

  Changes in `v2`:

  | Change | Reference |
  |--------|-----------|
  | Replaced | Training → Business travel becomes Training → Expenses (travel section) |
  | Removed | Business travel → Expenses (Business travel no longer exists) |
  | Added | AI usage → Information security (no confidential data in AI tools) |
  | Added | AI usage → Code of conduct |

- **References are written with name, code and section**, e.g. "see the
  Expenses and per diems policy (POL-FIN-003), section 4". The code scheme is
  set when the documents are written (ADR 0014).
- **General policies may name a restricted document and state that it is
  restricted, but never include its content.**

## Consequences

- The map yields a four-step chain — Training → Business travel → Expenses →
  annex 5a — used for the hardest combined question in the evaluation set
  ("if I travel to another province for a course, what is covered and who
  approves it?"). In `v2` the chain shortens to Training → Expenses → annex 5a.
- Every reference must point to a section that exists and actually covers the
  topic; a reference to a missing section is a defect in the documents.
- The evaluation set needs questions where an employee follows a reference to
  annex 5a: the expected answer says the information is in a restricted
  document and suggests whom to ask, without any approval amounts.
- A restricted document may reference a general one (Compensation → Training);
  this exposes nothing.
- In `v2`, no document may still reference Business travel.
