---
name: sorono-api-endpoint
description: Add a typed API endpoint in `services/api/<domain>.ts` with a Zod schema at the boundary and a matching MSW handler for tests. Use when the user asks to "add an endpoint", "wire a new API call", or to create a service function for a backend route.
---

# API endpoint (services/api + MSW mock)

## Trigger

User asks to add/wire a new HTTP endpoint. Examples:
- "Add `POST /auth/login` endpoint"
- "Wire `GET /users/me`"
- "Create a service function for the OTP send endpoint"

## Workflow

1. **Gather info from the user** (ask only what's not already provided):
   - Domain (e.g. `auth`, `user`, `otp`, `customer`)
   - Function name in PascalCase (e.g. `Login`, `GetMe`, `Send`)
   - HTTP method (GET / POST / PATCH / DELETE)
   - Path (e.g. `/auth/login`)
   - Request body schema (if applicable) — Zod fields
   - Response schema — Zod fields
   - Auth required? (default yes)

2. **Check existing files**:
   - Read `services/api/client.ts` to confirm `api()` helper signature
   - Read `services/api/<domain>.ts` if it exists, otherwise plan to create it
   - Read `__tests__/mocks/<domain>.ts` if it exists

3. **Propose the changes** (show diff/preview):
   - Add Zod schema in `services/api/<domain>.ts` (or its types file)
   - Add service function
   - Add MSW handler in `__tests__/mocks/<domain>.ts`
   - Wait for user validation.

4. **Write the files after confirmation**.

## Templates

### Service function template

```ts
// services/api/<domain>.ts
import { z } from "zod";
import { api } from "./client";

export const <Name>RequestSchema = z.object({
  // TODO: request fields
});

export const <Name>ResponseSchema = z.object({
  // TODO: response fields
});

export type <Name>Request = z.infer<typeof <Name>RequestSchema>;
export type <Name>Response = z.infer<typeof <Name>ResponseSchema>;

export const <Domain>Service = {
  <name>: async (body: <Name>Request): Promise<<Name>Response> => {
    const data = await api<unknown>("<path>", {
      method: "<METHOD>",
      body: JSON.stringify(body),  // omit for GET
      auth: <true|false>,
    });
    return <Name>ResponseSchema.parse(data);
  },
};
```

### MSW handler template

```ts
// __tests__/mocks/<domain>.ts
import { http, HttpResponse } from "msw";
import type { <Name>Response } from "@/services/api/<domain>";

export const <domain>Handlers = [
  http.<method>("*<path>", async () => {
    // TODO: mock response
    const response: <Name>Response = {
      // ...
    };
    return HttpResponse.json(response);
  }),
];
```

## Constraints

- **Zod at the boundary**: every service function MUST validate the response with `.parse()` before returning.
- **No business logic** in the service — only HTTP plumbing and Zod parsing.
- **No `fetch` direct** — always go through `api()` from `./client`.
- **`auth: false`** only for unauthenticated endpoints (login, customer lookup pre-OTP, etc.).
- Path conventions: lowercase, kebab-case in URL segments (`/customer-lookup` not `/customerLookup`).

## After writing

Remind the user:
- If the endpoint is consumed by a feature hook, update `features/<feature>/use<Feature>.ts` to call `<Domain>Service.<name>()` instead of any inline fetch.
- Run tests to ensure MSW handler is wired in the test setup.
