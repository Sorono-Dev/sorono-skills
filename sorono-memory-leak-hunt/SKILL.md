---
name: sorono-memory-leak-hunt
description: Hunt common JavaScript memory leaks in a React Native / Expo codebase — uncleaned event listeners, intervals/timeouts not cleared, subscriptions without unsubscribe, refs holding large objects, closures over component state. Read-only audit. Use when the user asks to "find memory leaks", "check for leaks", or when the app's RAM grows over time.
---

# JS memory leak hunt

## Trigger

Examples:
- "Find memory leaks in `features/`"
- "App memory grows on navigation — find why"
- "Audit for leaks before release"

## Background

Mobile apps have tighter memory budgets than web. A leak that's invisible on a 16 GB laptop crashes a 2 GB Android phone after 10 minutes. Common JS-side leak shapes in React Native:

1. **Subscription created in `useEffect`, never cleaned up** — listeners, intervals, navigation focus listeners, push notification handlers, NetInfo subscribers, etc.
2. **Closure captures component state, stored in a long-lived global** — pushes a callback into a module-level array, never removes it.
3. **Ref holding a large object indefinitely** — `useRef(bigParsedJson)` that's never reset.
4. **Zustand/Redux store growing without bound** — every navigation pushes a new entry into an array that's never trimmed.
5. **Image cache held in JS state** — base64 strings or large blobs in a Map keyed by something that grows.

## Workflow

1. **Scope**: file, folder, or PR diff.

2. **Run the patterns below**. Each is a regex-style or AST-style heuristic — false positives are possible, so the output flags **suspects**, not guaranteed leaks.

3. **Produce a report** with locations and recommended cleanups. **Read-only.**

## Detection patterns

### 🔴 Subscriptions without cleanup

`useEffect` that creates a subscription but returns nothing (or returns the wrong thing).

| API | Cleanup required |
|---|---|
| `AppState.addEventListener` | call `.remove()` on the returned subscription |
| `Linking.addEventListener` | same |
| `NetInfo.addEventListener` | the call returns an unsubscribe fn |
| `Keyboard.addListener` | `.remove()` on returned subscription |
| `Notifications.addNotificationReceivedListener` | `.remove()` |
| `navigation.addListener('focus', ...)` | unsubscribe fn returned |
| `BackHandler.addEventListener` | `.remove()` |
| `Animated.Value.addListener` | `removeListener(id)` |
| `EventEmitter.addListener` | `.remove()` |

```tsx
// ❌
useEffect(() => {
  const sub = AppState.addEventListener("change", handle);
  // no return → leak
}, []);

// ✅
useEffect(() => {
  const sub = AppState.addEventListener("change", handle);
  return () => sub.remove();
}, []);
```

### 🔴 `setInterval` / `setTimeout` without `clearInterval` / `clearTimeout`

```tsx
// ❌
useEffect(() => {
  const id = setInterval(tick, 1000);
}, []);

// ✅
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

`setTimeout` is less critical (auto-resolves once), but if the component unmounts before it fires and the callback touches state, it produces a warning *and* keeps state alive until the timer fires.

### 🔴 Promises that touch state after unmount

```tsx
// ❌
useEffect(() => {
  fetch(url).then((r) => r.json()).then(setData);
}, []);

// ✅ — use an isMounted flag, or AbortController, or TanStack Query (handles this for you)
useEffect(() => {
  const ctrl = new AbortController();
  fetch(url, { signal: ctrl.signal })
    .then((r) => r.json())
    .then(setData)
    .catch((e) => { if (e.name !== "AbortError") throw e; });
  return () => ctrl.abort();
}, []);
```

### 🟠 Module-level mutable state that grows

```ts
// ❌ — top-level array, pushed to in components, never cleared
const eventLog: Event[] = [];
export function logEvent(e: Event) { eventLog.push(e); }
```

Flag any top-level `let`/`const` array/Map/Set that gets `.push` / `.set` / `.add` called on it from inside a component or hook.

### 🟠 Zustand stores with unbounded growth

```ts
// 🟠
const useLogStore = create((set) => ({
  entries: [],
  add: (e) => set((s) => ({ entries: [...s.entries, e] })),  // grows forever
}));
```

Flag any Zustand `set` that appends to an array without a cap or eviction policy.

### 🟡 Refs holding large objects

```ts
const heavyRef = useRef<BigParsedThing | null>(null);
// 🟡 — never reset to null
```

Heuristic: a `useRef` whose value is set to something larger than a primitive, and is never reset to `null` in a cleanup.

### 🟡 Closures captured in long-lived structures

Inline callbacks passed to `globalEmitter.on(...)`, `EventBus.subscribe(...)`, etc. without a matching `.off`/`unsubscribe` — keep the surrounding closure alive.

## Output template

```markdown
# Memory leak hunt — <scope>

**Files reviewed**: N
**Verdict**: 🔴 ACT / 🟠 REVIEW / ✅ OK

## 🔴 Subscriptions without cleanup

### `features/home/useAppState.ts:12`
```tsx
useEffect(() => {
  const sub = AppState.addEventListener("change", handle);
}, []);
```
**Fix**: `return () => sub.remove();`

## 🔴 Intervals without clear

### `features/clock/useTicker.ts:8`
```tsx
const id = setInterval(tick, 1000);
```
**Fix**: store the id and `clearInterval(id)` in cleanup.

## 🟠 Unbounded growth

### `stores/log.store.ts:14`
```ts
entries: [...s.entries, e]  // no cap
```
**Fix**: cap to last N (e.g. `s.entries.slice(-100).concat(e)`).

## 🟡 Refs holding large objects

### `features/parser/useDoc.ts:22`
```ts
const parsed = useRef<ParsedDoc | null>(null);
```
**Fix**: reset to `null` in cleanup if the component is long-lived.
```

## Constraints

- **Read-only**: never modify code.
- **Heuristic**: these are *suspects*. Some patterns are intentional (e.g., a global event bus by design). Report findings — let the dev judge.
- **False positives**: `useEffect` returning `undefined` is sometimes fine if no subscription was created. Only flag when a known leaky API is used inside the effect.
- **Don't flag TanStack Query / Zustand `subscribe` returned from hooks** — those auto-cleanup.

## After reporting

Suggest:
- "Address the 🔴 findings first — they leak per mount/unmount cycle."
- "For deep memory profiling, use Xcode Instruments (Allocations + Leaks) on iOS, Android Studio's Profiler (Heap Dump) on Android."
- "On long-running screens, force-trigger GC in dev (`global.gc?.()` if exposed) and watch memory after a few navigations."
