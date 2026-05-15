---
name: sorono-component-create
description: Create a dumb UI component in `components/<category>/` with typed Props, NativeWind styling, accessibility basics, and an optional test skeleton. Use when the user asks to "create a component", "add a UI component", or "scaffold a Button/Input/Card".
---

# Component create (dumb UI)

## Trigger

Examples:
- "Create a `Button` component"
- "Add an `EmailField` form input"
- "Scaffold a `Toast` feedback component"

## Workflow

1. **Gather info** (ask if not provided):
   - Component name in PascalCase
   - Category: `forms/`, `feedback/`, `layout/`, or top-level (default top-level)
   - Variant prop? (e.g. Button variant: primary / secondary)
   - Test skeleton? (default no — only for critical inputs like PinKeypad, OtpInput)

2. **Determine the file path**:
   - Top-level: `components/<Name>.tsx`
   - Categorized: `components/<category>/<Name>.tsx`

3. **Propose the file content** with the template below, **ask for confirmation**, then write.

## Template

```tsx
import { View, Text, type ViewProps } from "react-native";
// import { cn } from "@/lib/cn";  // if using nativewind classnames util

type Props = {
  // TODO: props
};

export function <Name>({ ...rest }: Props & ViewProps) {
  return (
    <View
      accessibilityRole="<role>"
      className="<nativewind-classes>"
      {...rest}
    >
      {/* TODO: JSX */}
    </View>
  );
}
```

## Component contract (enforce in the generated file)

- **Props in, JSX out** — no API calls, no global store reads (only theme/i18n if needed)
- **No imports** from `features/` or `services/`
- **Style via tokens** — `className="bg-surface text-primary"` not `className="bg-#fff"`
- **Accessibility** — set `accessibilityRole`, `accessibilityLabel` when applicable
- **Hit targets** — for tappable elements, ensure min size 44pt (`className="min-h-[44px] min-w-[44px]"`)

## Variant pattern (if requested)

```tsx
type Variant = "primary" | "secondary" | "ghost";

type Props = {
  variant?: Variant;
  // ...
};

const variantClasses: Record<Variant, string> = {
  primary: "bg-primary text-white",
  secondary: "bg-surface text-primary border border-primary",
  ghost: "bg-transparent text-primary",
};

export function <Name>({ variant = "primary", ...rest }: Props) {
  return <View className={`px-4 py-3 rounded-lg ${variantClasses[variant]}`} {...rest} />;
}
```

## Optional test skeleton

```tsx
// components/<category>/<Name>.test.tsx
import { render, screen } from "@testing-library/react-native";
import { <Name> } from "./<Name>";

describe("<Name>", () => {
  it("renders without crashing", () => {
    render(<<Name> />);
    // TODO: assert visible output
  });
});
```

## Constraints

- Do not create a test for trivial components (Button, Card, Avatar). Tests are for components with logic (`PinKeypad`, `OtpInput`, `PhoneField` with validation).
- Keep components small — if it exceeds ~80 lines, it likely belongs in `features/`.
- Don't fabricate variants or props the user hasn't asked for.
