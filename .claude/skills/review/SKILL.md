# Skill: /review — Pull Request Review

Triggered by: `/review` or `/review <PR number>`

## What this skill does

Performs a structured code review of the current branch (or a specific PR) and outputs a
prioritised report covering correctness, security, style, and test coverage.

## Steps Claude will follow

1. **Understand scope**
   - If a PR number is given: fetch the diff via `gh pr diff <number>` or GitHub API.
   - Otherwise: diff the current branch against `main` with `git diff main...HEAD`.

2. **Review dimensions** (check each in order):
   - **Correctness** — logic errors, off-by-ones, unhandled edge cases, null dereferences.
   - **Security** — injection risks (SQL, shell, XSS), hardcoded secrets, insecure defaults.
   - **Performance** — N+1 queries, unnecessary allocations, missing indices.
   - **Style & conventions** — adherence to CLAUDE.md code style rules.
   - **Tests** — are new code paths covered? are existing tests likely to break?

3. **Output format**

```
## PR Review: <title or branch name>

### 🔴 Must Fix
- [file:line] description

### 🟡 Should Fix
- [file:line] description

### 🟢 Suggestions
- [file:line] description

### ✅ Looks Good
- summary of what was done well
```

4. Ask the user before making any edits. Review is read-only unless the user says "fix it."

## Usage examples

```
/review
/review 42
/review main..feature/my-branch
```
