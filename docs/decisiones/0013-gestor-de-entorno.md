# ADR 0013 — Environment and dependency manager: uv

- Status: Accepted
- Date: 2026-12-18
- Decided by: project owner

## Context

The project is written in Python 3.12. It needs an isolated environment per
project, a declared list of dependencies and a lock of their exact versions, so
that the same code produces the same results on any machine. Reproducibility
matters especially for the evaluation set (ADR 0007): two evaluation runs must
use the same packages to be comparable.

The project runs on a personal PC (ADR 0008) and calls an external AI service;
it does not need locally compiled scientific or GPU packages.

## Alternatives considered

- **uv** — one tool that installs Python versions, creates the virtual
  environment and resolves, locks (`uv.lock`) and installs dependencies from
  the standard `pyproject.toml`; very fast. Relatively new (2024).
- **conda** — strong for scientific packages with C/CUDA dependencies; heavier
  and slower, environments live outside the project, locking is less natural.
- **pip + venv** — ships with Python and is universally known; no real
  lockfile and Python versions are managed by hand.
- **Poetry** — mature with a lockfile; slower than uv and does not manage
  Python versions.

## Decision

**The project uses uv** as its Python version, environment and dependency
manager.

## Consequences

- `pyproject.toml` declares the dependencies; `uv.lock` pins their exact
  versions and is committed; `.python-version` pins Python 3.12.
- `.venv/` is local, ignored by git and can always be rebuilt with `uv sync`.
- Everyday commands: `uv sync` to set up the environment, `uv add <package>`
  to add a dependency, `uv run <command>` to run inside the environment.
- Development-only tools (such as pytest) go in the `dev` dependency group.
