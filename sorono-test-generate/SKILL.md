---
name: sorono-test-generate
description: Generate a Jest test for a hook or a component in a React Native / Expo project, using `@testing-library/react-native` and MSW for API mocks. Use when the user asks to "generate tests for", "write tests for this file", or "scaffold a test".
---

# Test generator (Jest + RN Testing Library + MSW)

## Trigger

Examples:
- "Generate tests for `features/auth/useLogin.ts`"
- "Write a test for the `PinKeypad` component"
- "Scaffold tests for this hook"

## Workflow

1. **Read the source file** with `Read`.

2. **Classify**:
   - Hook (file starts with `use*`, exports a `use*` function)
   - Component (file exports a React component, has JSX)
   - Service (file in `services/api/`, exports an async function)
   - Pure function (file in `lib/`)

3. **Detect dependencies**:
   - `useMutation` / `useQuery` → MSW mocks needed
   - `useRouter` from `expo-router` → mock router
   - `useTranslation` → mock i18next
   - Direct service call → spy on the service via `vi.spyOn` (jest equivalent: `jest.spyOn`)
   - Zustand store → reset store before each test

4. **Propose the test file path**:
   - Hook: `features/<name>/__tests__/use<Name>.test.ts`
   - Component: `components/<...>/__tests__/<Name>.test.tsx` (or co-located `<Name>.test.tsx`)
   - Service: `services/api/__tests__/<domain>.test.ts`
   - Pure: `lib/__tests__/<name>.test.ts`

5. **Show the test content**, ask for confirmation, then write.

## Templates

### Hook test (with TanStack Query mock)

```ts
import { renderHook, waitFor, act } from "@testing-library/react-native";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { <Hook> } from "../<file>";
import { <Service> } from "@/services/api/<domain>";

function makeWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  );
}

describe("<Hook>", () => {
  beforeEach(() => {
    jest.restoreAllMocks();
  });

  it("returns the initial state", () => {
    const { result } = renderHook(() => <Hook>(), { wrapper: makeWrapper() });
    expect(result.current.isPending).toBe(false);
    // TODO: more initial state assertions
  });

  it("calls the service on submit and routes on success", async () => {
    const spy = jest.spyOn(<Service>, "<method>").mockResolvedValue({
      // TODO: mock response
    } as any);

    const { result } = renderHook(() => <Hook>(), { wrapper: makeWrapper() });

    act(() => {
      result.current.submit();
    });

    await waitFor(() => {
      expect(spy).toHaveBeenCalledTimes(1);
    });

    // TODO: assert navigation or state
  });

  it("exposes server error message on failure", async () => {
    jest.spyOn(<Service>, "<method>").mockRejectedValue(new Error("boom"));

    const { result } = renderHook(() => <Hook>(), { wrapper: makeWrapper() });
    act(() => { result.current.submit(); });

    await waitFor(() => {
      expect(result.current.serverError).toBe("boom");
    });
  });
});
```

### Component test

```tsx
import { render, screen, fireEvent } from "@testing-library/react-native";
import { <Component> } from "../<file>";

describe("<Component>", () => {
  it("renders provided label", () => {
    render(<<Component> label="Hello" />);
    expect(screen.getByText("Hello")).toBeTruthy();
  });

  it("calls onPress when tapped", () => {
    const onPress = jest.fn();
    render(<<Component> label="Tap me" onPress={onPress} />);
    fireEvent.press(screen.getByText("Tap me"));
    expect(onPress).toHaveBeenCalledTimes(1);
  });
});
```

### Service test (with MSW server)

```ts
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";
import { <Domain>Service } from "../<domain>";

const server = setupServer();
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe("<Domain>Service.<method>", () => {
  it("returns parsed data on success", async () => {
    server.use(
      http.<method>("*<path>", () => HttpResponse.json({ /* valid response */ }))
    );
    const result = await <Domain>Service.<method>({ /* args */ });
    // TODO: assertions
  });

  it("throws ApiError on 4xx/5xx", async () => {
    server.use(
      http.<method>("*<path>", () => HttpResponse.json({ message: "nope" }, { status: 400 }))
    );
    await expect(<Domain>Service.<method>({ /* args */ })).rejects.toThrow();
  });

  it("throws on invalid response shape (Zod parse fails)", async () => {
    server.use(
      http.<method>("*<path>", () => HttpResponse.json({ invalid: "shape" }))
    );
    await expect(<Domain>Service.<method>({ /* args */ })).rejects.toThrow();
  });
});
```

### Pure function test

```ts
import { <fn> } from "../<file>";

describe("<fn>", () => {
  it.each([
    ["input1", "expected1"],
    ["input2", "expected2"],
  ])("returns %s for %s", (input, expected) => {
    expect(<fn>(input)).toBe(expected);
  });
});
```

## Constraints

- **Don't test trivial components** (Avatar, Card with only JSX). Test logic-bearing units.
- **No snapshot tests** unless the user explicitly asks — they rot.
- **Use `jest.spyOn`** not raw `jest.mock` when possible — more readable.
- **Mock at the boundary** — services, not network. The MSW server is for full integration; spies on services are for hooks.
- **One assertion per `it`** when possible (or one logical assertion group). Split tests rather than chaining.

## After writing

Suggest:
- "Run `pnpm test <file>` to verify the test passes."
- "If MSW handlers are reused, move them to `__tests__/mocks/<domain>.ts`."
