# CLAUDE.md — Project Context for Claude Code

> This file is automatically loaded by Claude Code at the start of every session.
> Fill in the sections marked [EDIT] with your project-specific details.
> Delete sections that don't apply to your project.

---

## Project Overview

**Name:** [EDIT — e.g. "My Data Pipeline"]
**Language / Stack:** [EDIT — e.g. "Python 3.11, FastAPI, PostgreSQL"]
**Purpose:** [EDIT — one sentence on what this repo does]
**Docs / Wiki:** [EDIT — link to internal docs, Notion, Confluence, etc.]

---

## Repository Layout

```
[EDIT — paste the output of `tree -L 2` or describe key directories]

src/           # Main application code
tests/         # Test suite
notebooks/     # Jupyter notebooks (analysis, demos)
scripts/       # One-off utility scripts
docs/          # Documentation
```

---

## Workflow Conventions

- **Before editing:** restate which file/function will change and what will be removed vs added.
- **Confirm scope on ambiguous requests** — ask before deleting or replacing existing code.
- **Prefer editing existing files** over creating new ones.
- **No half-finished implementations.** If a task is too large, break it into checkpoints and stop for review.
- **Commit message style:** `<type>: <short description>` (e.g. `fix: correct NaN handling in loader`)

---

## Code Style

[EDIT — pick what applies]

- Formatter: `black` / `ruff` / `prettier` (run before committing)
- Linter: `flake8` / `eslint` / `mypy`
- Max line length: 88 / 100 / 120
- Docstrings: Google style / NumPy style / none
- Type hints: required on all public functions / optional

---

## Data & Analysis Conventions

- Use **raw individual data points** by default — do not winsorise, clip, or aggregate unless explicitly asked.
- Confirm any data transformation (log, normalise, filter) before applying it.
- Default plotting library: `seaborn` with `sns.set_theme(style="whitegrid")`.
- Do not replace existing plots — add new cells unless told otherwise.

---

## Testing

```bash
# [EDIT — your test command]
pytest tests/ -v
# or
npm test
```

- Tests must pass before any PR.
- Do not mock the database / external services unless the test is explicitly a unit test.
- When fixing a bug, add a regression test.

---

## Environment & Dependencies

```bash
# [EDIT — your setup commands]
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

**Known pins / constraints:**
- `numpy < 2.0` — required when using OpenCV ≤ 4.9 (ABI incompatibility with NumPy 2.x)
- [EDIT — add any other pinned packages and why]

---

## Common Commands

```bash
# [EDIT — commands Claude should know about]
make dev        # start dev server
make test       # run full test suite
make lint       # run linter + formatter check
make build      # production build
```

---

## External Systems

| System | Purpose | Where to look |
|--------|---------|---------------|
| [EDIT] | [EDIT]  | [EDIT — link or path] |

---

## Things Claude Should NOT Do

- Do not push to `main` / `master` directly — always create a branch.
- Do not commit `.env` files or secrets.
- Do not run destructive DB migrations without explicit confirmation.
- Do not install system packages (`apt`, `brew`) without asking first.
- [EDIT — add project-specific restrictions]
