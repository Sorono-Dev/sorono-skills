---
name: sorono-msw-mock-from-zod
description: Generate an MSW (Mock Service Worker) handler from an existing Zod schema, with realistic data via `@faker-js/faker`. Use when the user asks to "mock this endpoint", "generate MSW handlers", or "create a fake response".
---

# MSW mock from Zod schema

## Trigger

Examples:
- "Generate an MSW mock for `UserService.getMe`"
- "Mock the `/auth/login` endpoint"
- "Create a fake response from `OtpResponseSchema`"

## Workflow

1. **Locate the Zod schema** (ask the user if not clear):
   - Schema name (`OtpResponseSchema`, `UserSchema`, …)
   - File path (e.g. `services/api/auth.ts` or `types/api.ts`)

2. **Read the schema** to extract field types.

3. **Map each Zod type to a faker call**:

| Zod type | Faker call |
|---|---|
| `z.string()` | `faker.lorem.word()` |
| `z.string().email()` | `faker.internet.email()` |
| `z.string().uuid()` | `faker.string.uuid()` |
| `z.string().url()` | `faker.internet.url()` |
| `z.string().regex(/^\+\d{6,15}$/)` | hardcoded phone like `"+22461234567"` |
| `z.number()` | `faker.number.int({ min, max })` |
| `z.number().int().positive()` | `faker.number.int({ min: 1, max: 10000 })` |
| `z.boolean()` | `faker.datatype.boolean()` |
| `z.date()` | `faker.date.recent()` |
| `z.enum([...])` | `faker.helpers.arrayElement([...])` |
| `z.array(X)` | `faker.helpers.multiple(() => mock<X>(), { count: 3 })` |
| `z.object({...})` | recursive call |
| `z.literal("X")` | hardcoded `"X"` |
| `z.union([A, B])` | `faker.helpers.arrayElement([mock<A>(), mock<B>()])` |
| `.nullable()` | wrap in `faker.datatype.boolean() ? value : null` |
| `.optional()` | omit randomly |

4. **Propose the handler file** (default path: `__tests__/mocks/<domain>.ts`).

5. **Wait for confirmation**, then write.

## Output template

```ts
// __tests__/mocks/<domain>.ts
import { http, HttpResponse } from "msw";
import { faker } from "@faker-js/faker";
import { <Schema>, type <Type> } from "@/services/api/<domain>";

export function mock<Type>(overrides: Partial<<Type>> = {}): <Type> {
  return {
    // mapped fields based on schema
    ...overrides,
  };
}

export const <domain>Handlers = [
  http.<method>("*<path>", () => {
    return HttpResponse.json(mock<Type>());
  }),
];
```

## Example: full transformation

### Input — `services/api/user.ts`

```ts
export const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  name: z.string(),
  age: z.number().int().positive(),
  role: z.enum(["admin", "user"]),
  createdAt: z.date(),
});
```

### Output — `__tests__/mocks/user.ts`

```ts
import { http, HttpResponse } from "msw";
import { faker } from "@faker-js/faker";
import { type User } from "@/services/api/user";

export function mockUser(overrides: Partial<User> = {}): User {
  return {
    id: faker.string.uuid(),
    email: faker.internet.email(),
    name: faker.person.fullName(),
    age: faker.number.int({ min: 18, max: 80 }),
    role: faker.helpers.arrayElement(["admin", "user"]),
    createdAt: faker.date.recent(),
    ...overrides,
  };
}

export const userHandlers = [
  http.get("*/users/me", () => {
    return HttpResponse.json(mockUser());
  }),
];
```

## Constraints

- **Deterministic option**: if the user asks for deterministic data (for snapshot tests), use `faker.seed(N)` at the top of the file.
- **Always export the `mock<Type>` factory** with `overrides` — tests need to override specific fields.
- **Don't fabricate endpoints**: only generate handlers for paths the user provides or that exist in `services/api/<domain>.ts`.
- **Pin faker locale** to French (`faker.setLocale("fr")` or import `fakerFR`) if the user requests realistic French data.

## After writing

Suggest:
- "Add `<domain>Handlers` to the central MSW server setup (e.g. `__tests__/mocks/server.ts`)."
- "If `@faker-js/faker` is not installed, run `pnpm add -D @faker-js/faker`."
