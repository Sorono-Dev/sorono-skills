---
name: sorono-perf-audit
description: Run a read-only React Native / Expo performance audit on a file, folder, or PR diff. Detects common FPS-killers — inline functions in list `renderItem`, unstable `useEffect` deps, missing `React.memo` on row components, `console.log` left in code, props recreated on every render. Use when the user asks for a "perf audit", "performance check", or before shipping a feature.
---

# Performance audit (React Native / Expo)

## Trigger

Examples:
- "Audit perf on `features/home/`"
- "Run a perf check on this PR"
- "Why does this list feel janky?"

## Workflow

1. **Scope**: file, folder, or diff (`git diff main...HEAD`).

2. **Run each rule** below across the scope.

3. **Produce a report** grouped by severity. **Read-only — do not auto-fix.**

4. If the user asks for fixes, that's a separate request — they pick which violations to address.

## Detection rules

### 🔴 Critical (likely FPS impact)

| Rule | Pattern | Why it hurts |
|---|---|---|
| **Inline `renderItem` / `keyExtractor`** | `<FlashList renderItem={(item) => ...}` or `keyExtractor={(item) => item.id}` defined inline | Recreated every render → row memoization breaks → full list re-renders |
| **Inline object/array styles** | `style={{flex: 1}}`, `style={[styles.x, {opacity: v}]}` in a list row | New ref every render → `memo` bails out |
| **Inline callbacks passed to memoized children** | `<MemoButton onPress={() => doX()}` | Same — new ref every render |
| **`useEffect` with object/array literal deps** | `useEffect(fn, [{ a, b }])` or `[[...]]` | New ref every render → effect fires forever |
| **`useMemo` / `useCallback` without deps array** | `useMemo(() => fn())` (no second arg) | Recomputes every render — silent perf bug |
| **`console.log` in production code path** | `console.log(...)` anywhere outside `__DEV__` guard or `lib/log.ts` | Each call serializes args, blocks JS thread, leaks PII |
| **Synchronous JSON parse on > 50 KB strings** | `JSON.parse(longString)` in a render or effect | Blocks JS thread for tens of ms |

### 🟠 Warnings (often FPS impact)

| Rule | Pattern |
|---|---|
| **`FlatList` instead of `FlashList`** | `import { FlatList } from "react-native"` with a non-trivial list (≥ 20 items expected) |
| **`ScrollView` containing > 50 children** | `<ScrollView>` mapping over an array → suggest virtualization |
| **`Image` instead of `expo-image`** | `import { Image } from "react-native"` with remote `uri` source |
| **Unmemoized expensive computation** | `.filter().map().sort()` chain at top of component without `useMemo` |
| **Context value as object literal** | `<Ctx.Provider value={{ a, b }}>` → new ref every render, all consumers re-render |
| **`useState` for derived data** | `const [doubled, setDoubled] = useState(value * 2)` + `useEffect` to sync → should be `useMemo` |
| **Anonymous function in `Animated.View` style** | breaks Reanimated worklet hoisting |

### 🟡 Info (cleanup / consistency)

| Rule | Pattern |
|---|---|
| **Leftover `// TODO perf`** | Surface for the dev to address |
| **`setTimeout(0)` used as defer** | Suggest `InteractionManager.runAfterInteractions` or `requestAnimationFrame` |
| **`.forEach` + state setter in a loop** | Suggest `setState(prev => ...)` with a single update |

## Output template

```markdown
# Perf audit — <scope>

**Files reviewed**: N
**Verdict**: 🔴 BLOCK / 🟠 REVIEW / ✅ OK

## 🔴 Critical

### `<file>:<line>` — Inline renderItem
```tsx
<FlashList renderItem={(item) => <Row data={item} />} />
```
**Fix**: hoist `renderItem` with `useCallback` (stable deps), or define outside the component.

## 🟠 Warnings

### `<file>:<line>` — Context value is a new object every render
```tsx
<AuthContext.Provider value={{ user, logout }}>
```
**Fix**: wrap in `useMemo(() => ({ user, logout }), [user, logout])`.

## 🟡 Info

### `<file>:<line>` — `console.log` left in production code
```ts
console.log("user data", user);
```
**Fix**: remove, or guard with `if (__DEV__)`.
```

## Constraints

- **Read-only**: never modify files.
- **No fabrication**: report only patterns you actually found in the scope. Don't pad the report.
- **Skip `__tests__/`, `*.test.*`, `*.stories.*`** — different rules apply (mocks are fine, console.log is fine, etc.).
- **Pragmatic exceptions**: respect `// perf-audit: allow <rule>` inline comments.
- **Don't flag what the React Compiler handles**: if `babel.config.js` includes `babel-plugin-react-compiler`, downgrade inline-callback / inline-object findings from 🔴 to 🟡 (the compiler memoizes them automatically).

## After reporting

Suggest:
- "Fix the 🔴 findings first — they almost certainly cost FPS."
- "If `FlatList` → `FlashList` is flagged, run `/sorono-flashlist-convert`."
- "If React Compiler isn't enabled, run `/sorono-react-compiler-setup` — it removes ~80% of these inline-callback findings automatically."
