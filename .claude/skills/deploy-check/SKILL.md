# Skill: /deploy-check — Pre-Deploy Checklist

Triggered by: `/deploy-check`

## What this skill does

Runs a pre-deployment sanity check and produces a go/no-go report before any release.

## Steps Claude will follow

1. **Git state**
   - `git status` — are there uncommitted changes?
   - `git log main..HEAD --oneline` — any un-merged commits?
   - Confirm the branch is the intended release branch.

2. **Tests**
   - Run the project test command (from CLAUDE.md or inferred from config).
   - Report pass/fail. Block deploy on any failure.

3. **Secrets scan**
   - Grep for common secret patterns: `api_key`, `secret`, `password`, `token`, `Bearer`,
     `-----BEGIN`, AWS/GCP/Azure key patterns.
   - Flag any hits in files staged or recently changed.

4. **Dependency audit**
   - `pip-audit` (Python) or `npm audit --audit-level=high` (Node).
   - Report critical/high CVEs only.

5. **Config check**
   - Is `DEBUG=False` / production config active?
   - Are environment variables documented?

6. **Output**

```
## Deploy Check: <branch> → <target env>

### 🟢 GO
- [list of passing checks]

### 🔴 NO-GO — resolve before deploying
- [list of blocking issues]

### ⚠️ Warnings (non-blocking)
- [list of warnings]
```

Claude will not deploy — it only produces this report. Deployment must be triggered manually.
