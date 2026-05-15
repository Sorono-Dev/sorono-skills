---
name: sorono-mobile-security-review
description: Audit a React Native diff or set of files for common mobile security mistakes — PII in logs, direct fetch in features, missing Zod validation, sensitive data in non-secure storage, disabled cert pinning, hardcoded secrets. Use when the user asks for a "security review", "audit the PR", or before merging changes to a banking / fintech app.
---

# Mobile security review

## Trigger

Invoked before merging a PR or after a coding session. Examples:
- "Review this PR for security issues"
- "Audit the changes I made"
- "Run a security check on `features/auth/`"

## Workflow

1. **Determine the scope** (ask if unclear):
   - Current branch diff vs `main` (default)
   - A specific file or folder
   - Staged changes only

2. **Read the diff / files**:
   - `git diff main...HEAD` for branch
   - `git diff --staged` for staged
   - Direct file reads otherwise

3. **Check every rule below**. For each finding, classify severity:
   - 🔴 **Critical** — must fix before merge
   - 🟠 **Warning** — should fix
   - 🟡 **Info** — worth knowing

4. **Output a structured report** (template below). Do NOT auto-fix — only report.

## Checks (mandatory)

### 🔴 Critical

| Rule | Detection |
|---|---|
| **PII in logs** | `console.log(...phone)`, `console.log(...pin)`, `console.log(...otp)`, `console.log(...token)`, `console.log(...jwt)`, `console.log(...password)` |
| **Sensitive data in non-secure storage** | `mmkv.set(...pin...)`, `AsyncStorage.setItem(...token...)` — any secret stored outside `expo-secure-store` |
| **Cert pinning disabled** | Removal of `sslPinning:` from `services/api/client.ts`, or Approov config disabled |
| **Hardcoded secrets** | Strings matching `sk_*`, `pk_*`, JWT-like strings, API keys, base64 secrets longer than 20 chars in source |
| **Direct fetch in features/** | `fetch(` or `axios(` inside `features/**/*.ts` (must go through `services/api/`) |
| **Missing Zod validation on API response** | `await api(...)` followed by direct return without `.parse()` |
| **Disabled HTTPS** | `http://` in production URLs (not `localhost`) |

### 🟠 Warning

| Rule | Detection |
|---|---|
| `console.log` left in code | Any `console.log(` outside dev-only blocks |
| Missing `auth: false` on public endpoints | New service function with no `auth` flag |
| Missing input validation in hooks | `useMutation` mutation function without prior Zod check |
| TypeScript `any` introduced | `: any` in new code |
| `@ts-ignore` or `@ts-expect-error` without comment | Type escape hatches without justification |
| Force-update bypass | Modification of min-version check logic |
| Idle timer disabled | Changes to `useIdleTimer` that lengthen or skip the timeout |

### 🟡 Info

| Rule | Detection |
|---|---|
| Long PR | More than 400 lines of diff |
| No tests added | New `features/` or `services/` file without corresponding test |
| Missing i18n | Hardcoded `<Text>` strings (run `/sorono-i18n-extract` to fix) |

## Output template

```markdown
# Mobile security review — <branch / file>

**Scope**: <file count / line count>
**Verdict**: 🔴 BLOCK / 🟠 REVIEW / ✅ OK

## 🔴 Critical findings (N)

### 1. <Rule name> — `<file>:<line>`
```
<code excerpt>
```
**Issue**: <one sentence>
**Fix**: <suggestion>

## 🟠 Warnings (N)

(same format)

## 🟡 Info (N)

(same format)

## Summary

- Files reviewed: N
- Critical: N | Warning: N | Info: N
- **Recommendation**: <block / approve with fixes / approve>
```

## Constraints

- **Read-only skill**: never modify files. Report only.
- **Don't open-source vulnerabilities**: when reporting, never include the actual secret value (mask it).
- **False positives**: if a rule fires on something that's actually safe (e.g. a `console.log` in a `__tests__/` file), mark as info, not warning.
- **Cross-reference with OWASP MASVS**: tag findings with the MASVS control they relate to (e.g. `MSTG-STORAGE-1` for non-secure storage of secrets).
