---
name: sorono-react-compiler-setup
description: Configure the React Compiler (`babel-plugin-react-compiler`) in an Expo / React Native project. The compiler auto-memoizes components, props, and hooks at build time — removing ~80% of manual `useMemo` / `useCallback` / `React.memo`. Also installs the ESLint plugin to catch rules-of-React violations. Use when the user asks to "enable the compiler", "setup React Compiler", or "auto-memoize".
---

# React Compiler setup

## Trigger

Examples:
- "Enable React Compiler"
- "Setup the React compiler in this project"
- "Auto-memoize the app"

## What it does

The React Compiler is a build-time optimizer (still in early adoption as of 2026). It rewrites your components to memoize values, components, and callbacks automatically. Done right, it:

- Removes the need for most `useMemo` / `useCallback` / `React.memo`
- Eliminates many "inline function passed to memoized child" perf bugs
- Has near-zero runtime cost (the compiler emits hand-written memoization)

It requires **strict adherence to the Rules of React** — the ESLint plugin enforces them.

## Prerequisites

- React 19+ (React Compiler is designed for it; works on React 18 as well via the bridge runtime)
- Expo SDK 52+ recommended (works on earlier with manual Babel config)
- Hermes engine (default)

## Workflow

1. **Verify prerequisites**: read `package.json` for React + Expo versions. If React < 18, abort and tell the user.

2. **Propose the install command** (don't run without confirmation):

   ```bash
   npx expo install babel-plugin-react-compiler eslint-plugin-react-compiler
   ```

3. **Propose the Babel config edit**. Show the diff against `babel.config.js` and wait for confirmation.

4. **Propose the ESLint config edit**. Show the diff against `eslint.config.js` (or `.eslintrc.js`).

5. **Apply edits after confirmation**.

6. **Suggest verification**: run the app, watch for console warnings, check that build still succeeds.

## File templates

### `babel.config.js` (Expo)

```js
module.exports = function (api) {
  api.cache(true);
  return {
    presets: ["babel-preset-expo"],
    plugins: [
      ["babel-plugin-react-compiler", {
        // target: "19",     // default; set "18" if on React 18 with the bridge
        // sources: (filename) => filename.includes("src/"),  // optional scoping
      }],
      // ... your other plugins (reanimated MUST stay last)
      "react-native-reanimated/plugin",
    ],
  };
};
```

**Important order**: the React Compiler plugin must come **before** `react-native-reanimated/plugin`. Reanimated must always be the last plugin.

### `eslint.config.js` (flat config)

```js
import reactCompiler from "eslint-plugin-react-compiler";

export default [
  // ... existing config
  {
    plugins: { "react-compiler": reactCompiler },
    rules: {
      "react-compiler/react-compiler": "error",
    },
  },
];
```

### `.eslintrc.js` (legacy config)

```js
module.exports = {
  // ...
  plugins: ["react-compiler"],
  rules: {
    "react-compiler/react-compiler": "error",
  },
};
```

## Optional opt-in/opt-out

To scope the compiler to a folder (recommended when introducing it to an existing codebase):

```js
["babel-plugin-react-compiler", {
  sources: (filename) => filename.includes("src/features/"),
}]
```

To opt out a specific component or hook:

```tsx
function MyComponent() {
  "use no memo";
  // ...
}
```

To opt **in** explicitly (when running in opt-in mode):

```tsx
function MyComponent() {
  "use memo";
  // ...
}
```

## Verification checklist (suggest to the user)

After setup:
- [ ] `pnpm typecheck` passes
- [ ] `pnpm lint` runs the `react-compiler/react-compiler` rule
- [ ] App boots in dev without console warnings about "rules of React"
- [ ] Run a release build to confirm no transform errors

## Constraints

- **Don't run install commands automatically** — propose them and wait for confirmation.
- **Don't edit `babel.config.js` if the project doesn't have one** — first ensure it exists (Expo projects almost always do, but verify).
- **Reanimated plugin order**: if you see `react-native-reanimated/plugin`, the compiler plugin must be added *before* it. Never reorder Reanimated to anywhere but last.
- **Don't enable on a codebase with widespread rules-of-React violations without warning the user**: the ESLint plugin will surface many errors at once. Suggest enabling the rule as `"warn"` initially if the codebase is old.
- **Watch for incompatibilities**: some older libs use legacy refs or class components — the compiler skips them but may warn. Don't fight the warnings, just suggest the user audit those files.

## After setup

Suggest:
- "Run `pnpm lint` to see what the ESLint plugin flags — usually a small list of fixable violations."
- "Remove manual `useMemo` / `useCallback` / `React.memo` only **after** the compiler is verified to run on those files. The compiler handles them but redundant manual memoization is harmless."
- "If you hit a compile error you can't explain, opt that file out with `'use no memo';` and file a minimal repro in the React repo."
- "Re-run `/sorono-rerender-check` and `/sorono-perf-audit` — many findings will now be 🟡 instead of 🔴 since the compiler handles them."
