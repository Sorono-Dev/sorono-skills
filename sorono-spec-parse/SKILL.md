---
name: sorono-spec-parse
description: Parse a feature specification (PDF or markdown) and extract a structured dev checklist — screens, hooks, services, error states, acceptance criteria. Use when the user provides a Notion / Confluence / PDF spec and wants to turn it into a backlog.
---

# Spec parser → dev checklist

## Trigger

User shares a feature spec (PDF, markdown, Notion export) and wants a development plan. Examples:
- "Parse this spec and tell me what to build"
- "Extract the acceptance criteria from 3_OTPVerification.pdf"
- "Generate a dev checklist for this feature"

## Workflow

1. **Load the spec**:
   - If PDF → use `Read` with `pages: "1-N"` or full
   - If markdown → use `Read`
   - If URL (Notion, Confluence) → use `WebFetch`

2. **Extract these sections** (regardless of source format):
   - **Feature title** and ID (e.g. `WI-1653`, "OTP Verification")
   - **User story** (one sentence)
   - **Behaviors & states** (list of UI states)
   - **Acceptance criteria** (numbered list)
   - **Error handling** (error messages, error codes)
   - **Open points / decisions to make** (anything flagged "to confirm")
   - **References** (Figma links, linked specs)

3. **Generate a structured markdown file** with the layout below.

4. **Propose the output path** (e.g. `docs/specs-parsed/<feature-name>.md`) and **ask for confirmation** before writing.

## Output template

```markdown
# <Feature Title> — dev checklist

> Source: <file or URL>
> Spec ID: <WI-xxxx>
> User story: <one sentence>

## Screens to create

- [ ] `<route-path>` → `<screen-component-name>` — <one-line purpose>

## Hooks / features

- [ ] `features/<name>/use<Name>.ts` — <what it does>

## API endpoints (services/api/)

- [ ] `<Domain>Service.<method>()` — `<HTTP_METHOD> <path>` — <purpose>

## State machine

If the feature has multiple states, list them with transitions:

| From | Event | To | Side effect |
|---|---|---|---|

## i18n keys to add

- [ ] `<namespace>:<key>` — "<French wording>"

## Error messages to handle

| Code / scenario | UX message (FR) | Action |
|---|---|---|

## Acceptance criteria (from spec)

- [ ] <verbatim AC 1>
- [ ] <verbatim AC 2>
...

## Open points to clarify

- <verbatim open question from spec>

## Suggested implementation order

1. **API + mocks** — `services/api/<domain>.ts` + MSW handlers (use `/sorono-api-endpoint`)
2. **Feature scaffold** — `features/<name>/` (use `/sorono-feature-scaffold`)
3. **i18n keys** — add to `locales/fr/<namespace>.json`
4. **Screen wiring** — register routes in `app/`
5. **Tests** — unit + Maestro E2E happy path
```

## Constraints

- **Verbatim AC**: keep acceptance criteria word-for-word — they are the contract.
- **No invention**: do not fabricate hooks, screens, or endpoints not derivable from the spec. If the spec is vague, flag it under "Open points to clarify" instead of guessing.
- **Cross-references**: if the spec mentions another feature (e.g. "redirect to Customer Lookup"), note it but don't assume implementation details.

## After writing

Suggest:
- "Now run `/sorono-api-endpoint` for each endpoint listed."
- "Now run `/sorono-feature-scaffold` for each feature listed."
