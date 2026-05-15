---
name: sorono-tti-markers
description: Instrument app startup in a React Native / Expo project with performance markers (`nativeAppStart`, `appCreationEnd`, `contentVisible`) using `react-native-performance`. Reports Time-to-Interactive reliably and can ship metrics to Sentry. Use when the user asks to "measure TTI", "instrument startup", or "track boot time in Sentry".
---

# TTI markers setup

## Trigger

Examples:
- "Instrument TTI"
- "Measure app startup time"
- "Add boot perf markers + ship to Sentry"

## Background

TTI (Time-to-Interactive) is the most important boot-time metric: from icon tap to "user can do something useful". Without explicit markers you can't measure it reliably across cold/warm/prewarm starts, so you can't tell whether a change improved or regressed startup.

`react-native-performance` exposes:
- **Native markers** the OS emits: `nativeAppStart` (process spawn), `nativeAppEnd` (Obj-C/Kotlin app init done)
- **Custom markers** you add: `appCreationStart`, `appCreationEnd`, `contentVisible`, etc.
- A `Performance` API mirroring the web `performance.mark` / `performance.measure`

You then ship the spans to Sentry (or any tracer) for real-user monitoring.

## Workflow

1. **Detect environment**: read `package.json`. Confirm Expo, RN version. Note if Sentry is already installed (`@sentry/react-native`).

2. **Propose the install** (don't run without confirmation):
   ```bash
   npx expo install react-native-performance
   ```

3. **Propose the files to create/edit**:
   - `lib/perf.ts` — wrapper with marker helpers
   - `app/_layout.tsx` (Expo Router) or `App.tsx` — inject `appCreationStart` / `appCreationEnd`
   - The "ready" screen (e.g. `app/(tabs)/index.tsx`) — mark `contentVisible` when the first useful data is rendered
   - Sentry integration (if present)

4. **Show diffs, wait for confirmation, then write.**

## File templates

### `lib/perf.ts`

```ts
import performance, { PerformanceObserver, type PerformanceEntry } from "react-native-performance";

export { performance };

export function mark(name: string) {
  performance.mark(name);
}

export function measure(name: string, start: string, end: string) {
  try {
    performance.measure(name, start, end);
  } catch {
    // marker missing; ignore
  }
}

export function onMeasure(cb: (entry: PerformanceEntry) => void) {
  const obs = new PerformanceObserver((list) => {
    list.getEntries().forEach(cb);
  });
  obs.observe({ type: "measure", buffered: true });
  return () => obs.disconnect();
}
```

### `app/_layout.tsx` (Expo Router) — mark app creation boundaries

```tsx
import { mark, measure } from "@/lib/perf";

// Top of the file — runs as soon as JS evaluates
mark("appCreationStart");

export default function RootLayout() {
  useEffect(() => {
    mark("appCreationEnd");
    measure("nativeToJS", "nativeAppEnd", "appCreationEnd");
    measure("appCreation", "appCreationStart", "appCreationEnd");
  }, []);

  return /* ... */;
}
```

### First useful screen (e.g. `app/(tabs)/index.tsx`)

```tsx
import { useEffect } from "react";
import { mark, measure } from "@/lib/perf";

export default function HomeScreen() {
  const { data, isPending } = useQuery(/* ... */);

  useEffect(() => {
    if (!isPending && data) {
      mark("contentVisible");
      measure("TTI", "nativeAppStart", "contentVisible");
    }
  }, [isPending, data]);

  return /* ... */;
}
```

### Sentry integration (only if `@sentry/react-native` is detected)

In `lib/perf.ts`, add:

```ts
import * as Sentry from "@sentry/react-native";

export function shipMeasuresToSentry() {
  return onMeasure((entry) => {
    Sentry.metrics.distribution(entry.name, entry.duration, {
      unit: "millisecond",
      tags: { type: "tti" },
    });
  });
}
```

And call `shipMeasuresToSentry()` once at app start in `_layout.tsx`.

## Recommended markers to instrument

| Marker | When |
|---|---|
| `nativeAppStart` | Auto, from OS — process spawn |
| `nativeAppEnd` | Auto — native app init done |
| `appCreationStart` | Top of `_layout.tsx` / `App.tsx` — JS bundle starts evaluating |
| `appCreationEnd` | Inside `useEffect` of root layout — React tree mounted |
| `contentVisible` | When the first useful data is rendered on the entry screen (not splash, not skeleton) |
| `firstInteractive` (optional) | When the user can tap something meaningful — usually = `contentVisible` |

## Cold vs warm start

`react-native-performance` lets you query the boot type:

```ts
import performance from "react-native-performance";
const kind = performance.timeOrigin; // native time origin; differs by boot type
```

For reliable measurement: **only report TTI from cold starts**. Tag the metric with `bootType: "cold" | "warm" | "prewarm"` and filter dashboards by `cold` only.

You can detect cold start heuristically: `nativeAppStart` to `appCreationStart` delta > 500 ms typically means cold.

## Constraints

- **Don't auto-install** — propose and wait.
- **Don't add the Sentry integration if Sentry isn't already installed** — that's a separate skill.
- **Don't mark `contentVisible` from the splash screen** — that defeats the purpose. Mark it from the first screen with real data.
- **Avoid measuring in `__DEV__` only for dashboards**: dev builds are 5–10× slower. Either skip dev runs in production dashboards, or tag with `env: "dev" | "prod"` and filter.
- **Don't double-instrument**: if the project already uses `@shopify/react-native-performance` or a custom Sentry transaction for app start, surface that and suggest consolidating rather than adding a second layer.

## After setup

Suggest:
- "Run a release build (`pnpm ios --configuration Release` / `pnpm android --variant=release`) — TTI in dev is meaningless."
- "Test on the **lowest-end target device** — Android entry-level is where TTI bites."
- "Watch the Sentry dashboard for a week to establish a baseline before optimizing."
- "If TTI > 3s on a mid-range Android, the next wins are usually: drop barrels (`/sorono-barrel-export-check`), shrink bundle (`/sorono-bundle-size-audit`), defer non-critical JS work behind `InteractionManager.runAfterInteractions`."
