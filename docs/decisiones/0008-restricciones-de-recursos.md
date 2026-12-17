# ADR 0008 — Resource and environment constraints

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

Constraints come from reality (money, time, hardware) and rule out technology
options before they are compared. Known hardware: Intel i7-4770 (2013), 16 GB
RAM, NVIDIA GTX 650 with 2 GB, too old for running AI models, so any local
model would run on the CPU only. A small local model on this CPU generates a
few words per second; with the per-sentence verification of ADR 0005, a full
answer could take tens of seconds or more.

## Alternatives considered

- **Budget:** zero (local models or free tiers) / up to ~5 €/month / up to
  ~20 €/month.
- **Data leaving the machine:** never (design as a real company would) /
  allowed because the data is simulated / allowed, but the external service
  must be swappable for a local one.
- **Where it runs:** owner's PC only / PC plus online demo / PC now, online
  demo decided later.
- **Time available:** a few hours per week / about 10 h per week / high
  dedication with a deadline.

## Decision

- **Budget: up to about 5 € per month** for external services.
- **External services are allowed but must be swappable**: policies and
  questions may be sent to an external AI service, but the system must be able
  to switch to a local model without being rewritten. In a real company with
  real HR data, the local option would be the default.
- **It runs on the owner's PC.** It is designed so that an online demo is
  possible; whether to publish one is decided once the assistant works.
- **Time: about 20 hours per week.** (Amended on 2026-12-18; first recorded as
  a few hours per week.)

## Consequences

- The CPU is no longer the bottleneck for generation: heavy model work can use
  an inexpensive external service, and local models remain an option to
  compare against.
- Spending must be observable and capped so it stays within ~5 €/month (and
  so a future public demo cannot exhaust it).
- A swappable model layer is a design requirement, not an optimisation.
- With about 20 hours per week, the scope decided in phase 0 is feasible
  within a few months; the delivery strategy (ADR 0010) decides how it is
  sequenced.
- Being hosted only locally for now, no hosting costs apply; an online demo
  would add security and cost-control requirements.
