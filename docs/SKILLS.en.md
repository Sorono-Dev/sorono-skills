# Skills documentation — EN

Personal Claude Code skills toolbox for React Native / Expo projects. Every skill follows the **propose → confirm → write** workflow: the agent always shows the diff or the plan, then waits for validation before modifying files.

Table of contents:
- [Tier 1 — Scaffolding & quality](#tier-1--scaffolding--quality)
- [Tier 2 — Daily helpers](#tier-2--daily-helpers)
- [Tier 3 — Performance (audits)](#tier-3--performance-audits)
- [Tier 3 — Performance (setup & scaffold)](#tier-3--performance-setup--scaffold)

---

## Tier 1 — Scaffolding & quality

### `/sorono-feature-scaffold`

**What it does**: creates a full `features/<name>/` folder following the pragmatic-atomic architecture — orchestrator hook, screen, Zod types, test skeleton, `index.ts` exports.

**Why**: standardizes feature structure project-wide. Juniors write predictable code, seniors find their bearings in any module. One invocation = one module conforming to the architecture, zero debate about "where to put what".

**When to invoke**: "Create a login feature", "Scaffold the transactions feature", "Add an onboarding module".

---

### `/sorono-api-endpoint`

**What it does**: adds a typed endpoint in `services/api/<domain>.ts` with a Zod schema at the boundary and a matching MSW handler for tests.

**Why**: enforces the "Zod parse at every network boundary" rule. Juniors can't get away with `fetch().then(r => r.json() as MyType)` — they must go through the schema. Tests start with a ready-to-use mock.

**When to invoke**: "Add the POST /auth/otp endpoint", "Wire the service for fetching transactions", "Create the /users/me route".

---

### `/sorono-spec-parse`

**What it does**: reads a product spec PDF or markdown (Notion, Confluence) and extracts a structured dev checklist — screens, hooks, services, error states, acceptance criteria.

**Why**: turns a narrative spec into an actionable backlog without re-reading the document three times. Lets you size a feature and split it into tickets directly.

**When to invoke**: "Parse this Notion spec", "Pull a checklist from this PDF", "Break this doc into tickets".

---

### `/sorono-mobile-security-review`

**What it does**: read-only audit of a diff or set of files for common mobile security mistakes — PII in logs, direct `fetch` in `features/`, missing Zod validation, sensitive data in non-secure storage, disabled cert pinning, hardcoded secrets.

**Why**: fintech / banking apps have regulatory requirements (GDPR, MASVS L2). A forgotten `console.log(user)` leaking data can be expensive. This skill catches these mistakes systematically before merge.

**When to invoke**: "Security review on this PR", "Audit before merge", "Check for PII leaks".

---

### `/sorono-i18n-extract`

**What it does**: detects hardcoded strings in JSX (text, placeholders, accessibility labels) and replaces them with `t('namespace:key')` calls, then updates locale files.

**Why**: translation is always added late, and done manually you miss 30% of strings. Better to have a skill scan and propose a full diff than to hunt strings by hand.

**When to invoke**: "Extract i18n from this screen", "Internationalize this component", "Remove hardcoded strings".

---

## Tier 2 — Daily helpers

### `/sorono-component-create`

**What it does**: creates a dumb UI component in `components/<category>/` with typed Props, NativeWind classes, basic accessibility, and an optional test skeleton.

**Why**: enforces UI components / features separation. A component doesn't know where its props come from, never makes API calls. The skill prevents accidentally pulling dependencies toward `features/` or `services/`.

**When to invoke**: "Create a Button component", "Add an EmailField input", "Scaffold a Toast".

---

### `/sorono-pr-checklist`

**What it does**: generates a structured PR description with the quality / security / UX / tests / process checklist for an RN / Expo project, pre-ticking what can be verified from the diff.

**Why**: standardizes PRs, prevents "it compiles, I merge". Forces the author to ask the right questions (loading state, translated error messages, hit target ≥ 44pt) before review.

**When to invoke**: "Prepare the PR description", "Generate the PR body", "I'm about to open the PR".

---

### `/sorono-test-generate`

**What it does**: generates a Jest test for a hook, component, service, or pure function, using `@testing-library/react-native` and MSW for API mocks.

**Why**: a well-scaffolded test eventually gets finished. A test written from scratch never does. The skill produces a passing skeleton with the right imports and the project's standard patterns.

**When to invoke**: "Generate a test for useLogin", "Write a test for this component", "Scaffold tests for this feature".

---

### `/sorono-archi-check`

**What it does**: read-only verification that a file (or folder, or diff) respects the pragmatic-atomic architecture import rules — `services/` ⊄ `features/`, no direct `fetch` in `features/`, no business logic in `components/`, naming conventions.

**Why**: architecture erodes through small daily compromises. An automated check catches violations before they become a pattern you have to refactor later.

**When to invoke**: "Archi-check on features/auth", "Validate the imports in this file", "Run archi check before merge".

---

### `/sorono-msw-mock-from-zod`

**What it does**: generates an MSW handler from an existing Zod schema, with realistic data via `@faker-js/faker`.

**Why**: a mock consistent with the production schema avoids "passes in test, breaks in prod". Since data is generated from the schema, it stays valid automatically when the schema evolves.

**When to invoke**: "Mock this endpoint", "Generate MSW handlers", "Create a fake response from OtpResponseSchema".

---

## Tier 3 — Performance (audits)

All read-only. They report findings without touching the code.

### `/sorono-perf-audit`

**What it does**: React Native / Expo performance audit on a file, folder, or PR diff. Detects FPS-killers — inline functions in `renderItem`, unstable `useEffect` deps, missing `React.memo`, leftover `console.log`, props recreated on every render.

**Why**: 80% of RN jank comes from unnecessary re-renders, not slow native code. These patterns are mechanical to detect and tedious to debug by hand with the profiler.

**When to invoke**: "Perf audit on features/home", "Why does this list feel janky?", "Perf check before shipping".

---

### `/sorono-bundle-size-audit`

**What it does**: analyzes the JS bundle, ranks third-party deps by weight, flags suspicious imports (full moment, full lodash, web-only libs) and suggests lighter alternatives.

**Why**: every MB of bundle = longer TTI on entry-level Android. Many devs add deps without realizing their cost. A periodic audit prevents silent bundle bloat.

**When to invoke**: "Bundle size audit", "Why is the bundle 4 MB?", "Find heavy deps before release".

---

### `/sorono-barrel-export-check`

**What it does**: detects barrel files (`index.ts` that re-export in bulk) that force Metro to load the entire folder on any import and kill TTI.

**Why**: a `lib/index.ts` re-exporting 14 files makes those 14 files (and their transitives) load on the first `import { foo } from "@/lib"`. On startup, this cascades and can add hundreds of ms.

**When to invoke**: "Check the barrels", "Audit index.ts files", "Optimize TTI".

---

### `/sorono-view-flatten-check`

**What it does**: detects nested `<View>` chains that block Fabric's View Flattening. Excess nesting = inflated native hierarchy, slower layout, more memory.

**Why**: Fabric (New Architecture) can collapse "decorative" Views (just for padding/flex) at the native level — but only if they don't have a prop that creates a layer (`backgroundColor`, `onLayout`, `pointerEvents`). Spotting useless chains buys you perf for free.

**When to invoke**: "Check view nesting", "Audit JSX structure", "This screen scrolls heavy".

---

### `/sorono-memory-leak-hunt`

**What it does**: hunts common JS memory leaks — uncleaned listeners, intervals/timeouts without `clear`, subscriptions without `unsubscribe`, refs holding large objects, closures captured in long-lived structures.

**Why**: on mobile, memory budgets are tight. A leak invisible on a 16 GB MacBook crashes a 2 GB Android phone after 10 minutes. These patterns are systematic but easy to miss in review.

**When to invoke**: "Find memory leaks", "RAM grows on every navigation", "Audit before release".

---

### `/sorono-rerender-check`

**What it does**: detects unnecessary re-render patterns — global state used for local data, oversized React Context, unmemoized list rows, props that change identity every render.

**Why**: a Provider that produces a new object on every render re-renders *every* consumer. A Zustand store mixing high- and low-frequency data cascades useless renders on every keystroke. These patterns are local but their effects are global.

**When to invoke**: "Check rerenders", "Find render bottlenecks", "This screen lags when I type".

---

## Tier 3 — Performance (setup & scaffold)

These skills write code after confirmation.

### `/sorono-react-compiler-setup`

**What it does**: configures the React Compiler (`babel-plugin-react-compiler`) in an Expo / RN project. The compiler auto-memoizes components, props, and hooks at build time — removing ~80% of manual `useMemo` / `useCallback` / `React.memo`. Also installs the ESLint plugin to catch Rules of React violations.

**Why**: manual memoization is verbose, error-prone, and forgotten 9 times out of 10 by juniors. The compiler does it for them, better. Also activates a linter that teaches the rules by flagging violations.

**When to invoke**: "Enable React Compiler", "Setup the compiler", "Auto-memoize the app".

---

### `/sorono-tti-markers`

**What it does**: instruments app startup with `react-native-performance` (`nativeAppStart`, `appCreationEnd`, `contentVisible`) to measure TTI reliably. If Sentry is installed, ships measures to RUM.

**Why**: "the app boots in 2s" is meaningless without markers — cold, warm, and prewarm starts give wildly different numbers. Without instrumentation, you can't tell whether a change improved or regressed TTI.

**When to invoke**: "Measure TTI", "Instrument startup", "Track boot time in Sentry".

---

### `/sorono-flashlist-convert`

**What it does**: converts a `FlatList` / `SectionList` to `FlashList` (Shopify) with correct `estimatedItemSize`, stable `keyExtractor`, memoized `renderItem`, and proper recycling.

**Why**: FlashList recycles cells like RecyclerView / UICollectionView instead of mount/unmount. On long lists, 2–3× FPS gain, memory stays flat. But poorly configured (wrong `estimatedItemSize`, `keyExtractor={index}`) it's worse than FlatList. The skill avoids the pitfalls.

**When to invoke**: "Convert this list to FlashList", "Replace FlatList with FlashList", "Speed up this list".

---

### `/sorono-reanimated-animation`

**What it does**: scaffolds a high-performance animation with Reanimated 4. All animation logic runs in worklets on the UI thread — never the JS thread. Templates provided: entrance (mount), press feedback, gesture (swipe), continuous (pulse), value transition.

**Why**: RN's default `Animated` API drives animations from the JS thread — if the thread is busy (fetch, render), the animation stutters. Reanimated runs on the UI thread, independent: stays at 60/120 FPS under load.

**When to invoke**: "Animate this button", "Add a slide-up entrance", "Scaffold a Reanimated swipe".

---

### `/sorono-uncontrolled-form`

**What it does**: converts a controlled `TextInput` (state on every keystroke) to an uncontrolled input using refs — eliminating re-renders during typing. For perf-critical inputs: PIN, OTP, fast-typed fields, large forms.

**Why**: on entry-level Android, a `useState` triggering a render on every keystroke can drop typing from 60 FPS to 20 FPS. Storing the value in a ref and reading it on submit/blur frees the JS thread.

**When to invoke**: "Make this form uncontrolled", "Stop the rerender storm on typing", "Optimize this PinInput".

---

## Common conventions

- **Read-only by default** for audit skills: they report, they don't fix. If you want fixes, it's a separate request.
- **Propose → confirm → write** for skills that touch code: no file is modified without validation.
- **Pragmatic-atomic architecture**: `app/`, `components/`, `features/`, `services/`, `stores/`, `hooks/`, `lib/`, `styles/`, `types/`, `i18n/`. SOLID light: SRP + DIP only.
- **Default stack**: recent Expo SDK, TanStack Query, Zustand, Zod, native fetch, NativeWind, Jest + RTL + MSW.
