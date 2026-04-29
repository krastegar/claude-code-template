# Skill: /security-review — Security Audit

Triggered by: `/security-review`

## What this skill does

Runs a focused security audit of all changes on the current branch vs `main`, checking for
the OWASP Top 10 and common secrets exposure patterns.

## Steps Claude will follow

1. Diff the branch: `git diff main...HEAD`
2. Scan for each category below and report findings.

## Checklist

### Injection
- SQL queries built with string concatenation instead of parameterised queries
- Shell commands constructed from user input (`subprocess`, `os.system`, template strings)
- XSS: unsanitised user content rendered into HTML

### Broken Authentication / Session Management
- Hardcoded credentials, tokens, API keys, passwords
- Tokens stored in `localStorage` instead of `httpOnly` cookies
- Missing rate limiting on auth endpoints

### Sensitive Data Exposure
- PII or secrets committed to the repo (`.env`, private keys, JWT secrets)
- Logging of sensitive fields (passwords, tokens, SSNs)
- Unencrypted sensitive data at rest

### Security Misconfiguration
- Debug mode enabled in production config
- CORS set to `*` without justification
- Missing security headers (`Content-Security-Policy`, `X-Frame-Options`)

### Vulnerable Dependencies
- Run `pip-audit` / `npm audit` if package files changed

### Insecure Defaults
- World-readable file permissions
- Missing input validation at API boundaries

## Output format

```
## Security Review: <branch>

### 🚨 Critical
- [file:line] Issue — remediation suggestion

### ⚠️ High
- [file:line] Issue — remediation suggestion

### ℹ️ Informational
- [file:line] Note

### ✅ No issues found in
- [list of clean categories]
```

Review is read-only. Claude will not make edits unless the user explicitly asks.
