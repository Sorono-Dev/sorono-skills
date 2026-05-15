---
name: sorono-uncontrolled-form
description: Convert a controlled `TextInput` (state on every keystroke) to an uncontrolled input using refs — eliminating re-renders during typing in a React Native / Expo project. Use for perf-critical inputs (PIN keypad, OTP, fast-typed fields, large forms). Use when the user asks to "make this input uncontrolled", "stop the rerender storm on typing", or "optimize this form".
---

# Uncontrolled input conversion

## Trigger

Examples:
- "Make this form uncontrolled"
- "Why does typing in this field lag?"
- "Convert PinInput to uncontrolled"

## Background

The default React pattern in RN is a controlled input:

```tsx
const [text, setText] = useState("");
<TextInput value={text} onChangeText={setText} />
```

Every keystroke calls `setText` → component re-renders → if the component is deep or has heavy siblings, typing lags. On low-end Android with a 60 FPS budget of 16 ms per frame, even moderate render work blows that budget.

**Uncontrolled** = store the value in a `ref`, read it only when you need it (on submit, blur, debounce). The component doesn't re-render on keystroke, the keyboard stays smooth, validation can still run on blur or submit.

When uncontrolled wins:
- PIN / OTP keypads (typing is fast, every render hurts)
- Long forms (many fields, each `useState` adds re-render cost)
- Fields that just feed into onSubmit (no inline validation needed mid-typing)

When controlled is still right:
- Need to mask/format as the user types (phone number, card number)
- Need to show inline errors per-character
- Need to disable the submit button live based on value

## Workflow

1. **Read the source** to identify:
   - Where the value is needed (submit handler? side-effect? other input?)
   - Whether the field has live validation or masking
   - How many fields are in the form

2. **Decide**: convert to uncontrolled (full or hybrid), or keep controlled. If keeping controlled, just suggest moving the state down to the input component itself instead of converting.

3. **Propose the diff**, wait for confirmation, write.

## Pattern 1 — Single uncontrolled field

```tsx
import { useRef } from "react";
import { TextInput, View, Button, type TextInput as TextInputRef } from "react-native";

export function EmailField({ onSubmit }: { onSubmit: (email: string) => void }) {
  const inputRef = useRef<TextInputRef>(null);
  const valueRef = useRef("");

  const handleSubmit = () => {
    onSubmit(valueRef.current.trim());
  };

  return (
    <View>
      <TextInput
        ref={inputRef}
        defaultValue=""
        onChangeText={(t) => { valueRef.current = t; }}
        autoCapitalize="none"
        keyboardType="email-address"
      />
      <Button title="Submit" onPress={handleSubmit} />
    </View>
  );
}
```

Key points:
- `defaultValue` (not `value`) — RN won't try to control the input
- `onChangeText` writes to a ref, no `setState`
- The component doesn't re-render on keystroke

## Pattern 2 — Form with multiple uncontrolled fields

```tsx
import { useRef } from "react";
import { TextInput, View, Button } from "react-native";

type FormValues = { email: string; password: string };

export function LoginForm({ onSubmit }: { onSubmit: (v: FormValues) => void }) {
  const values = useRef<FormValues>({ email: "", password: "" });

  return (
    <View>
      <TextInput
        defaultValue=""
        onChangeText={(t) => { values.current.email = t; }}
        autoCapitalize="none"
        keyboardType="email-address"
      />
      <TextInput
        defaultValue=""
        onChangeText={(t) => { values.current.password = t; }}
        secureTextEntry
      />
      <Button title="Login" onPress={() => onSubmit(values.current)} />
    </View>
  );
}
```

## Pattern 3 — Imperatively read on demand

If you need the value sporadically (e.g., on blur), use the ref:

```tsx
const ref = useRef<TextInput>(null);
const onBlur = () => {
  // Can't read .value from TextInput ref directly; use the valueRef pattern instead.
};
```

`TextInput` does not expose `.value` on the ref in RN. Stick with the `valueRef` approach.

## Pattern 4 — Hybrid (uncontrolled + reactive submit state)

If you need to enable/disable the submit button based on whether fields are filled but don't need live validation per keystroke:

```tsx
const [canSubmit, setCanSubmit] = useState(false);
const values = useRef({ email: "", password: "" });

const updateCanSubmit = () => {
  setCanSubmit(values.current.email.length > 0 && values.current.password.length > 0);
};

<TextInput
  onChangeText={(t) => {
    values.current.email = t;
    updateCanSubmit();  // triggers one parent render — minimal
  }}
/>
```

Re-renders happen on the *toggle boundary* (empty → non-empty), not on every keystroke. Good middle ground.

## What to keep controlled

| Field type | Why |
|---|---|
| Phone with live formatting | Need to reformat the input mid-typing |
| Card number with spacing | Same |
| Search input with debounce | The debounced value drives the query — controlled with debounce is fine |
| Currency / amount with formatting | Same as phone |

For those, just minimize the re-render scope: keep the `useState` inside a small leaf component, don't lift it to the screen.

## Constraints

- **Don't propose uncontrolled for a field with live masking / formatting** — it breaks the UX.
- **Don't blindly convert all forms** — single-field forms with no perf issue don't benefit. Ask the user where the lag is.
- **`defaultValue` (not `value`)** — RN warns and may behave unexpectedly if you mix them.
- **Don't pair with TanStack Form unless asked**: TanStack Form has its own ref-based mode. If the project already uses TanStack Form, point to its uncontrolled mode instead of rolling raw refs.
- **Validation timing**: on blur or on submit only. Inline (per-keystroke) validation defeats the optimization.

## After writing

Suggest:
- "Test on a low-end Android device — typing latency is most visible there."
- "If you need live validation, schedule it with a debounced ref-read instead of inline state."
- "If the form grows complex (5+ fields, conditional rendering, async validation), consider TanStack Form (`@tanstack/react-form`) — its uncontrolled mode handles this pattern at scale."
