---
name: sorono-pr-checklist
description: Generate a structured pull request description with the standard quality/security/UX/tests/process checklist for a React Native / Expo project. Use when the user asks to "prepare the PR description", "open a pull request", or "write the PR body".
---

# PR description generator

## Trigger

Examples:
- "Prepare the PR description"
- "Generate the PR body"
- "I'm about to open the PR, give me the description"

## Workflow

1. **Gather context**:
   - Run `git log main..HEAD --oneline` to list commits on the branch
   - Run `git diff main...HEAD --stat` to list changed files
   - Ask the user for:
     - Ticket / issue link (Notion, Linear, etc.)
     - One-sentence summary
     - Screenshots if UI changes (paths)

2. **Generate the PR body** with the template below.

3. **Output**: paste the body to console (so the user can copy it into the GitHub/GitLab UI), or write it to `.pr-description.md` if requested.

## Template

```markdown
## Summary
<one to three sentences explaining what and why>

Ref: <ticket link>

## Changes
- <bullet 1>
- <bullet 2>
- <bullet 3>

## Screenshots
<paste or link images for UI changes>

## Test plan
- [ ] Manually tested the happy path on iOS
- [ ] Manually tested the happy path on Android (low-end device)
- [ ] Unit tests pass locally (`pnpm test`)
- [ ] Typecheck passes (`pnpm typecheck`)
- [ ] Lint passes (`pnpm lint`)
- [ ] Maestro E2E flow updated (if applicable)

## Checklist

### Code quality
- [ ] No hardcoded strings in JSX (i18n used)
- [ ] No `console.log` left in code
- [ ] No `any` in TypeScript
- [ ] No `@ts-ignore` without an explanatory comment
- [ ] All imports use the `@/` alias

### Security
- [ ] No secret/token/PII printed in logs
- [ ] Zod validation on user input AND API responses
- [ ] No direct `fetch` in `features/` (goes through `services/api/`)
- [ ] No sensitive data in non-secure storage
- [ ] Cert pinning intact

### UX
- [ ] Loading state visible on every async call
- [ ] Error messages translated (FR at minimum)
- [ ] Component works offline OR blocks with OfflineBanner
- [ ] Hit targets ≥ 44pt
- [ ] Tested on a low-end Android (or 1 GB RAM emulator)

### Tests
- [ ] New business logic has at least one unit test
- [ ] New critical components have a test
- [ ] MSW mocks updated if API changed

### Process
- [ ] PR is under 400 lines of diff (or split is justified)
- [ ] Title follows Conventional Commits (`feat:`, `fix:`, ...)
- [ ] Linked ticket ID is in the description
- [ ] Screenshot included if UI changed
```

## Constraints

- **Auto-tick what you can verify** from the diff:
  - "No `console.log` left in code" — check the diff for new `console.log` lines
  - "No `any` in TypeScript" — grep the diff
  - "Title follows Conventional Commits" — check the branch name or last commit
- **Don't auto-tick** anything that requires manual verification (testing on Android, screenshots, loading states).
- **Diff stats**: include "X files changed, +Y -Z" at the top of the Summary if helpful.

## After generating

Suggest:
- "Copy the description into the PR body on GitHub/GitLab."
- "Run `/sorono-mobile-security-review` once more before merging."
