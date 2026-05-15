# sorono — Claude Code Skills

Personal toolbox of Claude Code skills for React Native / Expo projects, plus generic patterns.

## Install

```bash
git clone <repo> ~/Github/sorono/claude-skills
for d in ~/Github/sorono/claude-skills/sorono-*; do
  ln -s "$d" ~/.claude/skills/$(basename "$d")
done
```

Or single skill:

```bash
ln -s ~/Github/sorono/claude-skills/sorono-feature-scaffold ~/.claude/skills/sorono-feature-scaffold
```

## Skills

### Tier 1 — scaffolding & quality
| Slash command | Purpose |
|---|---|
| `/sorono-feature-scaffold` | Create a full `features/<name>/` folder per pragmatic-atomic architecture |
| `/sorono-api-endpoint` | Add an endpoint in `services/api/<domain>.ts` with Zod schema + MSW mock |
| `/sorono-spec-parse` | Extract acceptance criteria and dev checklist from a PDF / markdown spec |
| `/sorono-mobile-security-review` | Audit a diff for PII leaks, missing Zod validation, direct fetch in features, etc. |
| `/sorono-i18n-extract` | Replace hardcoded JSX strings with `t('namespace:key')` and update locale files |

### Tier 2 — daily helpers
| Slash command | Purpose |
|---|---|
| `/sorono-component-create` | Create a dumb UI component with Props types + NativeWind |
| `/sorono-pr-checklist` | Generate a PR description with the quality/security/UX/tests checklist |
| `/sorono-test-generate` | Generate a Jest test (hook or component) with MSW / RN Testing Library |
| `/sorono-archi-check` | Verify a file respects import rules (services/ ⊄ features/, etc.) |
| `/sorono-msw-mock-from-zod` | Generate an MSW handler from a Zod schema (with faker data) |

### Tier 3 — performance & optimization (based on Callstack RN Optimization 2025)

Audits (read-only):
| Slash command | Purpose |
|---|---|
| `/sorono-perf-audit` | Detect FPS-killers — inline `renderItem`, unstable deps, `console.log`, etc. |
| `/sorono-bundle-size-audit` | Surface heavy deps (moment, full lodash, web-only libs) and bundle bloat |
| `/sorono-barrel-export-check` | Flag `index.ts` re-exports that inflate TTI |
| `/sorono-view-flatten-check` | Detect `<View>` chains that block Fabric View Flattening |
| `/sorono-memory-leak-hunt` | Find uncleaned listeners, intervals, refs holding large objects |
| `/sorono-rerender-check` | Find Context-value churn, fat stores, unmemoized list rows |

Setup / scaffold:
| Slash command | Purpose |
|---|---|
| `/sorono-react-compiler-setup` | Enable `babel-plugin-react-compiler` + ESLint plugin |
| `/sorono-tti-markers` | Instrument startup with `react-native-performance` (+ Sentry if present) |
| `/sorono-flashlist-convert` | Convert `FlatList` to `FlashList` with proper recycling |
| `/sorono-reanimated-animation` | Scaffold a Reanimated 4 animation (worklets on UI thread) |
| `/sorono-uncontrolled-form` | Convert a controlled input to uncontrolled (refs) for perf-critical fields |

## Documentation

Full reference for what each skill does and why:
- 🇫🇷 [docs/SKILLS.fr.md](docs/SKILLS.fr.md)
- 🇬🇧 [docs/SKILLS.en.md](docs/SKILLS.en.md)

## Conventions

All skills follow a **propose → confirm → write** workflow: they show a diff or a plan and wait for user validation before modifying files.

## Architecture reference

The skills assume the *pragmatic-atomic* architecture described in `pragmatic-react-native-guide`:
- `app/` — Expo Router routes (or React Navigation; router-agnostic)
- `components/` — dumb reusable UI
- `features/<name>/` — colocated logic + UI for one use-case
- `services/api/` — typed HTTP services (Zod boundary)
- `services/native/` — native module wrappers
- `stores/` — Zustand stores
- `lib/` — pure functions
- SOLID light: SRP + DIP only
