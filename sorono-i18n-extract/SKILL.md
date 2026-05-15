---
name: sorono-i18n-extract
description: Detect hardcoded user-facing strings in JSX (text, placeholders, accessibility labels) and replace them with `t('namespace:key')` calls, then add the key to the locale files. Use when the user asks to "extract i18n", "internationalize this screen", or "remove hardcoded strings".
---

# i18n extractor (i18next + react-i18next)

## Trigger

Invoked on a file, a folder, or a screen. Examples:
- "Extract i18n from `app/(auth-bootstrap)/otp.tsx`"
- "Internationalize this component"
- "Find and replace hardcoded strings in `features/auth/`"

## Workflow

1. **Resolve the scope**: which file(s) to process.

2. **Detect hardcoded strings**. Look for:
   - JSX children: `<Text>Some literal</Text>`, `<Button title="Send" />`
   - Props ending in label/title/placeholder/message/text: `placeholder="Email"`, `accessibilityLabel="Submit"`, `errorMessage="Required"`
   - Conditional expressions: `error && <Text>{error.message}</Text>` (leave these alone — they're dynamic)
   - String literals passed to functions named `Alert.alert(...)`, `toast(...)`

3. **Ignore** these false positives:
   - Strings that are clearly internal identifiers: `testID`, `accessibilityRole`, `keyboardType`
   - Strings in `__tests__/` files
   - Strings inside `// @i18n-ignore` comments
   - URL paths, route names
   - Single-character punctuation: `:`, `→`, etc.

4. **Determine the namespace**:
   - From the file path: `app/(auth-bootstrap)/otp.tsx` → namespace `auth` or `otp`
   - From the feature folder: `features/customer-lookup/` → namespace `customer-lookup`
   - From `components/`: namespace `common`
   - Ask the user if ambiguous.

5. **Generate keys** intelligently:
   - "Sign in" → `signIn` or `auth:cta.signIn`
   - "Invalid email" → `errors.invalidEmail`
   - "Welcome back, {name}" → `greeting` with `{{name}}` interpolation
   - Use camelCase for keys.

6. **Propose a diff** showing:
   - Each replacement (string → `t('namespace:key')`)
   - The keys to be added to `i18n/locales/fr/<namespace>.json`

7. **Wait for confirmation** before writing.

8. **Apply changes**:
   - Update the source file(s) — add `import { useTranslation } from "react-i18next"` if missing, add `const { t } = useTranslation("<namespace>")` near top of component
   - Update or create `i18n/locales/fr/<namespace>.json` with new keys
   - If `i18n/locales/en/<namespace>.json` exists, add empty placeholders or English translations (ask first)

## Transformation patterns

### Simple string

```tsx
// Before
<Text>Welcome</Text>

// After
const { t } = useTranslation("home");
<Text>{t("welcome")}</Text>
```

### Interpolation

```tsx
// Before
<Text>{`Hello, ${name}`}</Text>

// After
<Text>{t("greeting", { name })}</Text>
```

### Locale JSON
```json
{
  "greeting": "Bonjour, {{name}}"
}
```

### Props

```tsx
// Before
<TextInput placeholder="Email address" />

// After
<TextInput placeholder={t("emailPlaceholder")} />
```

## Constraints

- **Never invent translations**: insert the original French (or source-language) wording verbatim in the locale file. Translation review is a separate step.
- **Don't touch dynamic strings**: variables, template literals with code, computed values. Only literal strings.
- **Respect existing imports**: if `useTranslation` is already imported with a different namespace, ask the user before changing it.
- **Stable key names**: if the same string appears multiple times in the file, use the same key.

## After writing

Suggest:
- "Run lint to verify no hardcoded strings remain (`i18next/no-literal-string` rule if configured)"
- "Translate the new keys in non-default locales"
