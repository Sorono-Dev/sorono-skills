---
name: sorono-rerender-check
description: Detect unnecessary re-render patterns in a React Native / Expo codebase — global state used for local data, oversized React Context, unmemoized list rows, props that change identity every render. Read-only audit. Use when the user asks to "check rerenders", "find rerender bottlenecks", or when a screen feels slow during typing/scrolling.
---

# Re-render audit

## Trigger

Examples:
- "Check rerenders in `features/checkout/`"
- "Why does the keyboard lag this screen?"
- "Find rerender hotspots"

## Background

Most jank in React Native comes from too many React renders, not from slow native work. Common shapes:

1. **Global state used for local concerns** — `useAuthStore(s => s.user)` consumed in 30 places, then the store updates for an unrelated reason and all 30 re-render.
2. **React Context with a fat value** — one Provider that exposes everything; every consumer rerenders on any change.
3. **List rows without `memo`** — the parent re-renders, all 1000 rows re-render even if their data is identical.
4. **`useSelector`-style hooks without an equality check** — every store change causes a re-render even when the selected slice is unchanged.
5. **Inline props on memoized children** — defeats `memo` because props get a new identity every render.

## Workflow

1. **Scope**: file, folder, or PR diff.

2. **Run the patterns**. The output is a list of *suspects* — each pattern can be intentional, so flag don't fix.

3. **Produce a report**. **Read-only.**

## Detection patterns

### 🔴 Context Provider with a non-memoized object value

```tsx
// ❌
<AuthContext.Provider value={{ user, login, logout }}>
```

Every render of the Provider produces a new object → every consumer re-renders.

```tsx
// ✅
const value = useMemo(() => ({ user, login, logout }), [user, login, logout]);
<AuthContext.Provider value={value}>
```

### 🔴 Zustand selector that returns an object literal

```ts
// ❌ — new object every call, default equality (===) fails
const { user, isLoading } = useAuthStore((s) => ({ user: s.user, isLoading: s.isLoading }));

// ✅ — separate selectors
const user = useAuthStore((s) => s.user);
const isLoading = useAuthStore((s) => s.isLoading);

// ✅ — or use shallow equality
import { useShallow } from "zustand/react/shallow";
const { user, isLoading } = useAuthStore(useShallow((s) => ({ user: s.user, isLoading: s.isLoading })));
```

### 🔴 List row component not wrapped in `memo`

A component used as `renderItem` for `FlatList` / `FlashList` / `SectionList` and not wrapped in `React.memo`. The parent's re-render cascades through all rows.

### 🟠 `useState` for derived data with `useEffect` sync

```tsx
// ❌
const [doubled, setDoubled] = useState(value * 2);
useEffect(() => setDoubled(value * 2), [value]);

// ✅
const doubled = useMemo(() => value * 2, [value]);
```

### 🟠 Inline functions/objects on memoized children

```tsx
// ❌ — MemoRow re-renders every time even though data didn't change
<MemoRow onPress={() => handlePress(id)} style={{ padding: 8 }} />
```

### 🟠 Single fat store/context for unrelated concerns

A Zustand store or React Context that contains both:
- High-frequency data (cursor position, keystrokes, scroll offset)
- Low-frequency data (user profile, auth token)

Every keystroke triggers re-renders in everything consuming auth. Split the store.

### 🟡 Components that consume more than they use

A component that does `const auth = useAuthStore()` (whole store) but only reads `auth.user`. Subscribe to the slice instead.

### 🟡 Missing `key` or non-stable `key` in lists

`key={index}` on list items where the list is reorderable or filterable → React mis-matches and re-renders unnecessarily.

## Output template

```markdown
# Re-render audit — <scope>

**Files reviewed**: N
**Verdict**: 🔴 ACT / 🟠 REVIEW / ✅ OK

## 🔴 Critical

### `providers/AuthProvider.tsx:18` — Context value is a new object every render
```tsx
<AuthContext.Provider value={{ user, login, logout }}>
```
**Fix**: wrap in `useMemo`.

### `features/feed/FeedRow.tsx` — not memoized, used in FlashList
**Fix**: `export default React.memo(FeedRow)`.

## 🟠 Warnings

### `stores/app.store.ts` — fat store with mixed-frequency data
The same store holds `user` (changes on login) and `scrollY` (changes 60×/s). Split or use selective subscribes.

### `screens/Profile.tsx:24` — inline `onPress` on a memoized child
```tsx
<MemoButton onPress={() => save(form)} />
```
**Fix**: wrap `onPress` in `useCallback` with stable deps.

## 🟡 Info

### `features/list/ListItem.tsx:8` — `key={index}` on a sortable list
**Fix**: use a stable id.
```

## Constraints

- **Read-only**: never modify code.
- **React Compiler caveat**: if the project uses `babel-plugin-react-compiler`, the compiler memoizes inline callbacks and objects automatically. Downgrade those findings to 🟡 — they're stylistic at that point. Context-value patterns are still real (the compiler doesn't fix Provider-value identity for you).
- **Don't flag legitimate full-tree renders**: a theme provider toggling dark mode *should* re-render the whole tree once. That's the intent.
- **One assertion per finding**: don't pile reasons. Pick the strongest signal.

## After reporting

Suggest:
- "Address 🔴 findings first — they cascade widely."
- "Use the React DevTools Profiler (or Why Did You Render in dev) to confirm a suspect actually re-renders unnecessarily before refactoring."
- "If React Compiler isn't enabled, run `/sorono-react-compiler-setup` — it eliminates most inline-callback findings without manual work."
