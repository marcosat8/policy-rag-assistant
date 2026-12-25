# ADR 0021 — Where the generated PDF and Word files live

- Status: Accepted
- Date: 2026-12-25
- Decided by: project owner

## Context

The document generator (ADR 0020) turns the Markdown sources in `policies/`
into PDF and Word files. ADR 0020 left open where those files are written.

Generating and publishing are two different steps:

- **Generating** produces every file at once, base and `v2`, because both
  texts already exist in `policies/base/` and `policies/v2/`.
- **Publishing** places files in the simulated repository the assistant
  ingests (ADR 0012). That repository starts with the base set and later
  switches to `v2` (ADR 0017), so it shows only one version at a time.

The generator output therefore cannot be the simulated repository itself.

## Decision

The generator writes its output to a build directory, separated by version:

- `build/policies/base/`
- `build/policies/v2/`

`build/` is ignored by Git: its content is regenerated with one command from
`policies/`, which stays the single source of truth.

The simulated repository is fed from `build/policies/`, publishing the
version each scenario needs. How it does that is decided with the simulated
repository, not here.

## Consequences

- Generated files are never committed; anyone who needs them runs the
  generator.
- The generator can be built and checked (tables, header and footer,
  POL-OPS-001 §5 page break) before the simulated repository exists.
- Switching the simulated repository from base to `v2` is a publishing step
  that copies from `build/policies/v2/`; it never regenerates files.
