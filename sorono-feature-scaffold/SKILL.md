---
name: sorono-feature-scaffold
description: Scaffold a complete feature folder (`features/<name>/`) following the pragmatic-atomic architecture — orchestrator hook, screen, Zod types, test skeleton, and index exports. Use when the user asks to "create a feature", "scaffold a feature", or "add a new feature" in a React Native / Expo codebase.
---

# Feature scaffold (pragmatic-atomic)

## Trigger

Invoked when the user wants to create a new feature module in `features/<name>/`. Examples:
- "Create a feature `otp-verification`"
- "Scaffold the `customer-lookup` feature"
- "Add a new feature called `transfer`"

## Workflow

1. **Resolve the feature name**
   - Convert to `kebab-case` (e.g. `OTP Verification` → `otp-verification`)
   - Convert to PascalCase for component names (e.g. `OtpVerification`)
   - Convert to camelCase for hook (e.g. `useOtpVerification`)

2. **Ask the user three options before writing**:
   - **Scope**: hook only / hook + screen / hook + screen + types
   - **Test**: include `__tests__/use<Name>.test.ts` skeleton? (default yes)
   - **i18n**: pre-create `i18n/locales/fr/<name>.json` namespace? (default yes)

3. **Propose the file tree** to be created, then wait for confirmation:

```
features/<name>/
  use<Name>.ts             # orchestrator hook
  <Name>Screen.tsx         # screen (if requested)
  types.ts                 # Zod schemas + inferred types (if requested)
  index.ts                 # public exports
  __tests__/
    use<Name>.test.ts      # test skeleton (if requested)
```

4. **After confirmation**, create each file with the templates below.

## File templates

### `use<Name>.ts`

```ts
import { useState } from "react";
import { useMutation } from "@tanstack/react-query";
// import { <Name>Service } from "@/services/api/<name>";
// import { <name>Schema } from "./types";

export function use<Name>() {
  // TODO: implement orchestrator
  // - validate user input via Zod
  // - call service via useMutation / useQuery
  // - expose a clean object to the screen

  return {
    // state...
    // submit: () => ...
    // isPending: false,
    // error: null,
  };
}
```

### `<Name>Screen.tsx`

```tsx
import { Screen } from "@/components/layout/Screen";
import { use<Name> } from "./use<Name>";
import { useTranslation } from "react-i18next";

export default function <Name>Screen() {
  const { t } = useTranslation("<name>");
  const f = use<Name>();

  return (
    <Screen title={t("title")}>
      {/* TODO: UI */}
    </Screen>
  );
}
```

### `types.ts`

```ts
import { z } from "zod";

export const <name>Schema = z.object({
  // TODO: fields
});

export type <Name>Input = z.infer<typeof <name>Schema>;
```

### `index.ts`

```ts
export { use<Name> } from "./use<Name>";
export { default as <Name>Screen } from "./<Name>Screen";
export type { <Name>Input } from "./types";
```

### `__tests__/use<Name>.test.ts`

```ts
import { renderHook, waitFor } from "@testing-library/react-native";
import { use<Name> } from "../use<Name>";
// import { wrapper } from "@/__tests__/test-utils"; // QueryClientProvider wrapper

describe("use<Name>", () => {
  it("initializes with the expected default state", () => {
    const { result } = renderHook(() => use<Name>(), { /* wrapper */ });
    // TODO: assert initial state
  });
});
```

### `i18n/locales/fr/<name>.json`

```json
{
  "title": "<Name>"
}
```

## Constraints

- **Naming**: folders in `kebab-case`, hooks in `camelCase` (`useXxx.ts`), components in `PascalCase.tsx`.
- **Imports**: features can import from `services/`, `components/`, `lib/`, `stores/`, `hooks/`, `types/`. Never from another `features/X/` directly (use shared `lib/` or hoist).
- **No `fetch` in the hook** — always go through a service in `services/api/`.
- If a `services/api/<name>.ts` doesn't exist yet, suggest running `sorono-api-endpoint` first.

## Confirmation rule

Always show:
1. The list of files to be created (with full paths)
2. A preview of each file's content
3. Wait for explicit user confirmation before any `Write` call.
