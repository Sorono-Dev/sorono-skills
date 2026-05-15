---
name: sorono-bundle-size-audit
description: Analyze the JS bundle and surface heavy third-party deps in a React Native / Expo project. Reports the top size offenders, flags suspicious imports (full moment, full lodash, web-only libs), and suggests lighter alternatives. Use when the user asks for a "bundle audit", "why is the bundle so big", or before a release.
---

# Bundle size audit (Expo / Metro)

## Trigger

Examples:
- "Audit the bundle size"
- "Why is the bundle 4 MB?"
- "Find the heaviest deps before release"

## Workflow

1. **Generate the bundle stats** (read-only, no install):

   ```bash
   npx expo export --platform ios --dump-sourcemap --dump-assetmap --output-dir .bundle-audit
   ```

   This produces `.bundle-audit/_expo/static/js/ios/*.hbc` + a sourcemap. The sourcemap is the source of truth.

2. **Read `package.json`** to list installed deps with version, then cross-reference with the bundle map.

3. **Run the checks** below against `package.json` + sourcemap (when present).

4. **Produce a report** ranked by impact. **Read-only — never remove deps.**

## Checks

### 🔴 Suspicious imports (high payload, almost always fixable)

| Pattern | Issue | Suggested alternative |
|---|---|---|
| `import moment from "moment"` | ~70 KB minified, no tree-shaking, all locales bundled | `date-fns` (tree-shakable, ~2 KB per fn) or native `Intl.DateTimeFormat` |
| `import _ from "lodash"` | Full lodash ~25 KB even for one fn | `lodash-es` + named imports, or `lodash.<fn>` packages, or hand-rolled |
| `import { ... } from "lodash"` without `lodash-es` | Same — CJS doesn't tree-shake | Switch to `lodash-es` |
| `react-icons`, `react-feather`, `heroicons` (web SVG sets) | Web-targeted, often pulls react-dom shims | `lucide-react-native`, `@expo/vector-icons` |
| `axios` | ~13 KB | Native `fetch` + small wrapper |
| `uuid` (v9+) | Pulls polyfills | `expo-crypto` `randomUUID()` or `crypto.randomUUID()` |
| `crypto-js` | ~50 KB | `expo-crypto` |
| `react-native-vector-icons` (community, deprecated) | Larger + native-link required | `@expo/vector-icons` |

### 🟠 Heavy deps worth questioning

| Pattern | Note |
|---|---|
| Multiple chart libs (`victory-native` + `react-native-chart-kit` + `react-native-svg-charts`) | Pick one |
| `react-native-paper` + `nativewind` + raw RN styling | Pick one styling system |
| `redux` + `zustand` + `jotai` | Pick one state lib |
| Two HTTP clients (`axios` + `ky` + native fetch) | Pick one |
| `react-hook-form` AND `tanstack/react-form` AND `formik` | Pick one form lib |

### 🟡 Info

| Pattern | Note |
|---|---|
| Deps listed but never imported | Run `npx depcheck` and remove |
| `@types/*` in `dependencies` instead of `devDependencies` | Move them |
| Patches via `patch-package` | Document why — they bloat install + can rot |

## Optional deeper analysis

If the user wants more than `package.json`-level findings:

- **`react-native-bundle-visualizer`**: `npx react-native-bundle-visualizer` → opens a treemap of the actual bundle. Best signal.
- **Sourcemap explorer**: `npx source-map-explorer .bundle-audit/**/*.hbc.map` → HTML report sorted by byte count.

Mention these as next steps; don't run them unless asked.

## Output template

```markdown
# Bundle size audit

**Total deps**: N (X in `dependencies`, Y in `devDependencies`)
**Verdict**: 🔴 ACTION NEEDED / 🟠 REVIEW / ✅ OK

## 🔴 High-impact fixes

### `moment` (~70 KB)
Found at `services/api/transactions.ts:12`, `lib/format-date.ts:3`.
**Suggested**: replace with `date-fns` (~2 KB per imported function).

## 🟠 Worth questioning

### Two state libs installed
- `zustand` (used in 12 files)
- `@reduxjs/toolkit` (used in 1 file: `legacy/oldStore.ts`)

**Suggested**: migrate the one Redux file to Zustand, drop `@reduxjs/toolkit`.

## 🟡 Cleanup

### Unused deps (per `package.json` vs imports)
- `react-native-gesture-handler-v2` — not imported anywhere
- `@types/lodash` — `lodash` not in deps

## Next steps

To see the real bundle treemap:
```bash
npx react-native-bundle-visualizer
```
```

## Constraints

- **Read-only**: never remove deps, never edit `package.json`.
- **Don't recommend swaps blindly**: if the user's spec mandates a specific lib, respect it. Only flag, never demand.
- **Account for native code**: a dep with native code (e.g., `react-native-mmkv`) is not removable by JS bundle analysis alone — flag it but don't pretend it's pure JS.
- **Tree-shaking caveat**: Metro tree-shakes in production by default since SDK 50+, but only for ES modules. CJS-only deps don't tree-shake regardless.

## After reporting

Suggest:
- "Address the 🔴 first — those are the biggest wins."
- "Run `npx react-native-bundle-visualizer` for a visual treemap if you want to dig deeper."
- "If you want a real-world byte impact, compare bundle size before/after a swap with `expo export` + `du -sh`."
