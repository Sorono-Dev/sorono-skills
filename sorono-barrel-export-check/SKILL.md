---
name: sorono-barrel-export-check
description: Detect heavy barrel exports (`index.ts` that re-export many siblings) in a React Native / Expo project. Barrel files force Metro to load the entire folder when any single import is used, killing TTI. Use when the user asks to "check barrels", "audit index.ts files", or before optimizing app startup.
---

# Barrel export check

## Trigger

Examples:
- "Check the barrels in `features/`"
- "Audit `index.ts` files for TTI impact"
- "Is our `lib/index.ts` hurting startup?"

## Background — why this matters

A barrel file is an `index.ts` that re-exports from siblings:

```ts
// lib/index.ts
export * from "./formatDate";
export * from "./parsePhone";
export * from "./currency";
export * from "./crypto";
// ... 20 more
```

When **any** file does `import { formatDate } from "@/lib"`, Metro loads `lib/index.ts`, which loads **all** 20 files transitively. On startup, this snowballs through your dep graph and inflates TTI — sometimes by hundreds of ms.

The fix is almost always: import from the leaf module directly (`@/lib/formatDate`), and remove the barrel.

## Workflow

1. **Scope**: project root, or a specific folder.

2. **Find every `index.ts` / `index.tsx`** in `src/` (or `app/` / `features/` / `lib/` / `components/` / `hooks/` / `stores/` / `services/`).

3. **For each**, classify:
   - **Heavy barrel** — `export *` from 3+ files, OR named re-exports of 5+ symbols from siblings
   - **Light barrel** — re-exports 1–2 things (acceptable, often used as a public surface)
   - **Module entry** — the `index.ts` contains actual code, not just re-exports (fine)

4. **Cross-reference usage**: for each heavy barrel, count how many files import from it. High import count + heavy barrel = biggest TTI offender.

5. **Produce a report**. **Read-only.**

## Detection

A file is a "heavy barrel" if **all** are true:
- It only contains `export *` and/or `export { ... } from "..."` statements (no JSX, no real logic)
- It re-exports from 3+ distinct sibling files
- The folder it's in is imported via the barrel path (e.g., `from "@/lib"`) in 3+ places in the codebase

A file is **fine** if:
- It contains actual code beyond re-exports
- It exposes a single feature's public API (e.g., `features/auth/index.ts` exporting only the screen and one hook — that's the intended "feature boundary")

## Output template

```markdown
# Barrel export check

**Files reviewed**: N `index.ts` files
**Verdict**: 🔴 BLOCK / 🟠 REVIEW / ✅ OK

## 🔴 Heavy barrels (TTI risk)

### `lib/index.ts` — re-exports from 14 files, imported by 27 files
```ts
export * from "./formatDate";
export * from "./parsePhone";
// ... 12 more
```
**Impact**: every `import { x } from "@/lib"` loads all 14 modules.

**Fix**: delete this `index.ts`. Import leaves directly:
```ts
// before
import { formatDate, parsePhone } from "@/lib";
// after
import { formatDate } from "@/lib/formatDate";
import { parsePhone } from "@/lib/parsePhone";
```

## 🟠 Borderline

### `components/forms/index.ts` — re-exports 4 components, imported by 6 places
Acceptable if the forms folder is a coherent unit. Keep if it represents a public surface; remove if it's just convenience.

## ✅ OK (intended public surfaces)

- `features/auth/index.ts` — single feature entry point, exports 1 screen + 1 hook
- `features/onboarding/index.ts` — same pattern
```

## Constraints

- **Read-only**: never delete or modify files.
- **Respect feature boundaries**: a `features/<name>/index.ts` with a small, intentional surface is a *feature contract*, not a barrel offender. Don't flag those unless they re-export internals (forms, validators, sub-hooks) instead of the feature's public API.
- **Don't flag third-party**: ignore anything under `node_modules/`.
- **`node_modules` barrel offenders are not your problem here**: this skill is for first-party code. If a third-party lib's barrel is the issue, that's for `sorono-bundle-size-audit`.

## Why "delete the barrel" beats "use Metro's tree-shaking"

Even with Metro tree-shaking (SDK 50+), barrel files defeat dead-code elimination for CJS modules, and many libs in the RN ecosystem still ship CJS. Direct leaf imports are the only robust fix.

## After reporting

Suggest:
- "Remove the 🔴 barrels and rewrite the imports. Most editors do this with one find/replace per leaf."
- "If a barrel is genuinely a public API surface (one feature exposing N things), keep it but pin its contents to the minimum needed."
