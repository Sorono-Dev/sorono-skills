---
name: sorono-view-flatten-check
description: Detect nested `<View>` chains that prevent Fabric's View Flattening optimization in a React Native project. Excessive view nesting inflates the native view hierarchy, slows layout, and increases memory. Use when the user asks to "check view nesting", "audit JSX structure", or when scrolling feels heavy.
---

# View flattening check

## Trigger

Examples:
- "Check view nesting in `features/home/`"
- "Audit JSX for flatten violations"
- "Why is this screen so heavy on layout?"

## Background — what is View Flattening

Fabric (New Architecture) collapses pure-layout `<View>` wrappers into their parent at the native level — **but only when the View has no side-effects-creating props**. Specifically, a View can be flattened when:

- No `onLayout`, `onTouchStart`, `pointerEvents`, `accessibilityRole`, etc.
- No `nativeID`, no `testID` (testID actually doesn't block on iOS but does on Android in some versions)
- No `style` props that create a backing layer: `backgroundColor`, `borderRadius`, `shadow*`, `opacity` ≠ 1, `transform`, `overflow: hidden`
- No `collapsable={false}`

If those conditions hold, Fabric flattens the View away → no native view created → faster layout, less memory.

A nested chain of "decoration-only" Views — three or four Views stacked just to apply `padding`, `flex: 1`, `marginTop` — is the most common waste. It can usually collapse to one View, or zero (the parent takes the styles).

## Workflow

1. **Scope**: file, folder, or PR diff.

2. **Parse each `.tsx` file** and walk the JSX tree.

3. **Detect three patterns** (below).

4. **Produce a report** of flatten-blockers and unnecessary nesting. **Read-only.**

## Detection patterns

### 🔴 Unnecessary nesting (clear waste)

A `<View>` whose **only** child is another `<View>`, and the outer View has only layout styles (`flex`, `padding`, `margin`, `width`, `height`, `gap`, `alignItems`, `justifyContent`) → the two should be merged.

```tsx
// ❌
<View style={{ flex: 1 }}>
  <View style={{ padding: 16 }}>
    <Text>Hello</Text>
  </View>
</View>

// ✅
<View style={{ flex: 1, padding: 16 }}>
  <Text>Hello</Text>
</View>
```

### 🟠 Flatten-blocked Views with no clear reason

A `<View>` that has `collapsable={false}` set without a comment explaining why → suspect, ask for justification.

```tsx
<View collapsable={false}>  // 🟠 why?
```

### 🟡 Deep nesting (depth > 6 of plain Views)

Surface as info — sometimes legitimate (complex layouts), sometimes the symptom of a component that should be split.

## What is NOT a violation

Don't flag a View that has:
- `backgroundColor`, `borderRadius`, `border*`, `shadow*`, `overflow: hidden` → it intentionally creates a layer
- An `onLayout`, gesture handler, accessibility role, ref → it has a purpose
- Multiple children where the grouping is semantic (a card, a row)
- A `style` array with conditional members (`style={[base, isActive && active]}`) — that's a real layer

A wrapper that exists *for layout* is the target. A wrapper that exists *for visual identity or interaction* is not.

## Output template

```markdown
# View flatten check — <scope>

**Files reviewed**: N
**Verdict**: 🔴 BLOCK / 🟠 REVIEW / ✅ OK

## 🔴 Unnecessary nesting (merge candidates)

### `features/home/HomeScreen.tsx:42`
```tsx
<View style={{ flex: 1 }}>
  <View style={{ padding: 16 }}>
    <Header />
  </View>
</View>
```
**Fix**: merge into `<View style={{ flex: 1, padding: 16 }}>`.

## 🟠 Suspicious `collapsable={false}`

### `components/Sheet.tsx:18` — no comment justifying it
```tsx
<View collapsable={false}>
```
**Action**: add a comment explaining why (e.g. "needed for ref measurement"), or remove.

## 🟡 Deep nesting

### `features/dashboard/Card.tsx` — depth 8 of plain Views in one tree
**Action**: consider splitting into smaller components, or check if intermediate Views are needed.
```

## Constraints

- **Read-only**: never refactor JSX automatically. Layout merging looks safe but can break flex behavior in subtle ways (a `<View flex:1>` wrapping a `<View padding>` may not behave the same as one merged View if there are siblings).
- **Don't flag NativeWind / styled components blindly**: `<View className="flex-1 p-4">` followed by `<View className="bg-white">` is a real layer — the second View has a backgroundColor.
- **Skip styled wrappers**: a custom `<Card>` or `<Row>` component is opaque — only inspect the JSX inside, not the wrapper itself.
- **Don't propose flattening across Pressable / Touchable boundaries**: those are interactive layers, not decoration.

## After reporting

Suggest:
- "The 🔴 findings are mechanical merges — review and apply manually."
- "If you're not on the New Architecture yet, view flattening doesn't apply — these are still cleanup wins but less impactful."
- "For Android, use Layout Inspector in Android Studio to see the final native view count after fixes."
