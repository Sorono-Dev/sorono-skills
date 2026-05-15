---
name: sorono-flashlist-convert
description: Convert a `FlatList` / `SectionList` to Shopify's `FlashList` in a React Native / Expo project, with correct `estimatedItemSize`, stable `keyExtractor`, memoized `renderItem`, and proper recycling. Use when the user asks to "convert to FlashList", "swap FlatList for FlashList", or "speed up this list".
---

# FlashList conversion

## Trigger

Examples:
- "Convert this list to FlashList"
- "Replace FlatList with FlashList in `features/feed/`"
- "Speed up the transactions list"

## Why FlashList

`FlashList` recycles cells (Shopify's RecyclerView/UICollectionView-style approach) instead of mounting/unmounting them like `FlatList`. On long lists, FPS gain is dramatic (often 2–3×) and memory stays flat instead of growing.

## Prerequisites

- Install: `npx expo install @shopify/flash-list`
- API on v1+ (current). On v2 (when released), props change — check the version installed before applying templates.

## Workflow

1. **Locate the source** (ask if not clear):
   - The component file using `FlatList`
   - Its `renderItem`, `keyExtractor`, `data` shape

2. **Read the source** to extract:
   - The row component used
   - Whether `keyExtractor` exists and is stable
   - Whether `renderItem` is inline or memoized
   - Whether row heights are uniform or variable
   - Whether the list has multiple item types (header, ad row, post)

3. **Compute `estimatedItemSize`**:
   - Uniform rows: measure one row's height (ask the user, or read its style)
   - Variable rows: ask the user for the average row height; or compute on the fly with `onLoad` + `useState`
   - Default if unknown: 80

4. **Propose the diff**. Show before/after. Wait for confirmation.

5. **Write**.

## Conversion template

### Before — FlatList

```tsx
<FlatList
  data={items}
  renderItem={({ item }) => <Row data={item} />}
  keyExtractor={(item) => item.id}
/>
```

### After — FlashList

```tsx
import { FlashList } from "@shopify/flash-list";
import { memo, useCallback } from "react";

const Row = memo(function Row({ data }: { data: Item }) {
  return /* ... */;
});

function ItemsList({ items }: { items: Item[] }) {
  const renderItem = useCallback(({ item }: { item: Item }) => <Row data={item} />, []);
  const keyExtractor = useCallback((item: Item) => item.id, []);

  return (
    <FlashList
      data={items}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      estimatedItemSize={80}
    />
  );
}
```

## Required for correct recycling

| Prop / pattern | Why |
|---|---|
| `estimatedItemSize` | Required. FlashList sizes the recycler pool from this. Too small → frame drops; too big → memory waste |
| Stable `keyExtractor` | Stable across data updates. Using `index` defeats recycling |
| Row wrapped in `React.memo` | Otherwise every parent render re-renders every visible row |
| `renderItem` wrapped in `useCallback` (or hoisted) | Same — new identity defeats memoization |
| **No inline styles on the row's outer container** | Or wrap in `useMemo` — recycler reuses the View, inline styles re-allocate |

## Multiple item types (heterogeneous list)

If the list has rows of different shapes (e.g. header, post, ad), use `getItemType`:

```tsx
<FlashList
  data={items}
  renderItem={renderItem}
  keyExtractor={(item) => item.id}
  getItemType={(item) => item.kind}   // "header" | "post" | "ad"
  estimatedItemSize={80}
/>
```

Each `kind` gets its own recycler pool — critical for performance, otherwise FlashList tries to recycle across incompatible shapes and re-mounts.

## SectionList → FlashList

There's no direct `SectionList` replacement. Two options:

1. **Flatten with a sentinel**: convert sections to a flat array with `{ type: "header", ... }` and `{ type: "row", ... }`, use `getItemType`
2. **Use `MasonryFlashList`** if the layout fits

Propose option 1 by default — it's the simplest path.

## Common pitfalls (catch before writing)

- **Variable row heights with widely different sizes**: `estimatedItemSize` should be the average. Very wrong estimates cause stutter on fast scroll.
- **Rows with absolute positioning relative to siblings**: FlashList doesn't guarantee neighbor mount order. Refactor to self-contained rows.
- **`getItemLayout`**: not used in FlashList. Remove if present.
- **`ItemSeparatorComponent`**: works, but on heterogeneous lists prefer inline padding in each row type.
- **Sticky headers**: supported via `stickyHeaderIndices`, but performance degrades if there are many. Consider a separate sticky header outside the list.

## Constraints

- **Confirm the FlashList version before writing**: `npm ls @shopify/flash-list`. v1 vs v2 differ in API. Default to v1 unless v2 is installed.
- **Don't blindly add `useCallback` if the project uses React Compiler**: with the compiler enabled, manual `useCallback` is redundant. Still memoize the row component (`React.memo`) — the compiler doesn't memoize that for you.
- **Don't auto-install** — propose the install command and wait.
- **Don't replace the list if it has < 20 items**: FlashList's recycler overhead isn't worth it. Tell the user and skip.

## After writing

Suggest:
- "Run the screen on a low-end Android device — FlashList wins are most visible there."
- "If you see blank rows on fast scroll, lower `estimatedItemSize` to the smallest realistic row height."
- "Watch for the `FlashList` warning in dev about `estimatedItemSize` accuracy — it tells you when your estimate is way off."
