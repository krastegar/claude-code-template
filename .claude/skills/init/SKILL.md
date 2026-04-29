# Skill: /init — Initialise CLAUDE.md for a New Project

Triggered by: `/init`

## What this skill does

Surveys the repository and generates a populated `CLAUDE.md` tailored to the actual
codebase — replacing the generic template placeholders with real values.

## Steps Claude will follow

1. **Survey the repo**
   - `git log --oneline -10` — understand recent history and commit style
   - `ls` / `find . -maxdepth 2 -type f` — map top-level structure
   - Read `package.json`, `pyproject.toml`, `requirements.txt`, `Makefile`, `Dockerfile`, or
     `docker-compose.yml` if present — extract stack, scripts, and dependencies
   - Read any existing `README.md` for project description

2. **Draft CLAUDE.md sections**
   - Project Overview (name, stack, purpose from package/pyproject metadata)
   - Repository Layout (actual directory tree)
   - Common Commands (from Makefile targets or package.json scripts)
   - Environment & Dependencies (from requirements/lockfile, including any known pins)
   - Testing (infer test runner from `pytest.ini`, `jest.config`, `vitest.config`, etc.)

3. **Show the draft** to the user before writing.

4. **Write the file** only after user confirms with "looks good" or "go ahead."

5. **Offer to create** `.claude/settings.json` with appropriate `allow` permissions based
   on the commands discovered.

## Notes

- Never overwrite an existing `CLAUDE.md` — append a `## Suggested Additions` section instead.
- Keep the output concise — CLAUDE.md should be under 150 lines.
