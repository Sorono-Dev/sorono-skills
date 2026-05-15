---
name: sorono-archi-check
description: Verify that a file or a set of files respects the pragmatic-atomic architecture import rules and naming conventions — `services/` ⊄ `features/`, no direct `fetch` in `features/`, no business logic in `components/`. Use when the user asks for an "architecture check", "validate the imports", or before merging a feature.
---

# Architecture compliance check

## Trigger

Examples:
- "Check the architecture of `features/auth/`"
- "Validate imports on this file"
- "Run an archi check before I merge"

## Workflow

1. **Scope**: file, folder, or diff (`git diff main...HEAD`).

2. **For each file**, run the layered import rules below.

3. **Produce a report** with violations grouped by severity.

4. **Do not auto-fix** — report only. If the user wants fixes, they ask separately.

## Import rules (mandatory)

```
Allowed import directions (always inward, never outward):

  app/         can import from anywhere except itself
  features/   can import services/, components/, lib/, hooks/, stores/, types/
  services/   can import lib/, types/
  components/ can import components/, lib/, styles/, types/
  stores/    can import lib/, types/, services/native/
  hooks/     can import lib/, types/
  lib/       can ONLY import types/, other lib/, third-party — NO side effects
  types/     can ONLY import types/, third-party
  styles/    can ONLY import styles/, types/, third-party
  i18n/      isolated
```

### Forbidden patterns (critical)

| Rule | Pattern to detect |
|---|---|
| **services/ imports features/** | Any file under `services/` with `import ... from "@/features/..."` |
| **components/ imports features/** | Any file under `components/` with `import ... from "@/features/..."` |
| **components/ imports services/** | Same |
| **lib/ has side effects** | `lib/` file importing `react-native`, `expo-*`, `@react-native-*`, or using `fetch` / network APIs |
| **features/ uses raw fetch** | `fetch(` in `features/**/*.ts` (must go through `services/api/`) |
| **Cross-feature imports** | `features/A/` importing from `features/B/` (hoist to `lib/` or `hooks/`) |
| **Deep imports** | Importing internals of a feature (`features/X/internal/foo`) instead of via `features/X` (index.ts) |

### Naming rules (warnings)

| Rule | Check |
|---|---|
| Folders in `kebab-case` | `features/CustomerLookup/` → should be `customer-lookup/` |
| Hooks in `camelCase` starting with `use` | `features/auth/login-hook.ts` → should be `useLogin.ts` |
| Components in `PascalCase` | `components/button.tsx` → should be `Button.tsx` |
| Stores end in `.store.ts` | `stores/auth.ts` → should be `stores/auth.store.ts` |
| Tests in `__tests__/` adjacent to source | `features/auth/useLogin.test.ts` → `features/auth/__tests__/useLogin.test.ts` (config-dependent) |

### Other checks (info)

| Rule | Check |
|---|---|
| Feature has `index.ts` | Every `features/<name>/` should expose a single entry point |
| No barrel re-exports across layers | `index.ts` should only re-export from the same folder |
| `services/api/client.ts` is the only place that calls `fetch` | All other files use `api()` helper |

## Output template

```markdown
# Archi check — <scope>

**Files reviewed**: N
**Verdict**: 🔴 BLOCK / 🟠 REVIEW / ✅ OK

## 🔴 Critical (forbidden imports)

### `<file>:<line>` — services/ imports features/
```ts
import { ... } from "@/features/auth";  // ❌
```
**Fix**: hoist the shared code to `lib/` or invert the dependency.

## 🟠 Naming warnings

### `features/CustomerLookup/` should be `features/customer-lookup/`

## 🟡 Info

### `features/otp/` is missing `index.ts`
```

## Constraints

- **Read-only**: never modify files.
- **Pragmatic exceptions**: if the user explicitly comments `// archi-check: allow <rule>` next to a line, skip the check for that line. Report it as info though.
- **Aliasing**: assume `@/` maps to project root (or `src/` if configured). Resolve relative imports too (`../../services/...`).
