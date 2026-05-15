---
name: sorono-reanimated-animation
description: Scaffold a high-performance animation with Reanimated 4 in a React Native / Expo project. All animation logic runs in worklets on the UI thread — never the JS thread. Use when the user asks to "add an animation", "scaffold a Reanimated component", or "animate this on the UI thread".
---

# Reanimated 4 animation scaffold

## Trigger

Examples:
- "Animate this button press"
- "Add a slide-up entrance to this card"
- "Scaffold a Reanimated swipe gesture"

## Why Reanimated (and not `Animated` from RN)

The default `Animated` API runs the driver on the JS thread for any animation that touches non-native props. If the JS thread is busy (data fetch, re-render), the animation stutters. **Reanimated worklets run on the UI thread** — independent of JS — so animations stay 60/120 FPS even under load.

Reanimated 4 also supports CSS-style animations via `react-native-css-interop` and Tailwind/NativeWind, and exposes `Animated.View` with the Fabric pipeline.

## Prerequisites

- `react-native-reanimated` 4.x installed
- Babel config has `react-native-reanimated/plugin` as the **last** plugin
- New Architecture enabled (Reanimated 4 requires it)

Check before scaffolding:

```bash
npm ls react-native-reanimated
```

If not installed: `npx expo install react-native-reanimated` and verify the babel plugin is added (Expo SDK plugin usually handles this).

## Workflow

1. **Ask what the animation is** (if not clear):
   - **Entrance** (mount): fade in, slide in, scale in
   - **Press / tap feedback**: scale down on press
   - **Gesture-driven**: swipe to dismiss, pull to refresh, pinch
   - **Continuous**: loading spinner, pulse, shimmer
   - **Transition** (between values): height collapse, color shift

2. **Pick a template** (below). Confirm the file path with the user.

3. **Write the component**, then point the user to the import.

## Templates

### Entrance animation (mount)

```tsx
import Animated, { FadeInDown, FadeOut } from "react-native-reanimated";

export function Card({ children }: { children: React.ReactNode }) {
  return (
    <Animated.View
      entering={FadeInDown.duration(300).springify()}
      exiting={FadeOut.duration(200)}
      className="bg-surface rounded-2xl p-4"
    >
      {children}
    </Animated.View>
  );
}
```

### Press feedback (scale on press)

```tsx
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from "react-native-reanimated";
import { Pressable } from "react-native";

export function PressableScale({ onPress, children }: { onPress: () => void; children: React.ReactNode }) {
  const scale = useSharedValue(1);

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));

  return (
    <Pressable
      onPressIn={() => { scale.value = withSpring(0.95); }}
      onPressOut={() => { scale.value = withSpring(1); }}
      onPress={onPress}
    >
      <Animated.View style={animatedStyle}>{children}</Animated.View>
    </Pressable>
  );
}
```

### Gesture-driven (swipe to dismiss)

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withTiming,
  runOnJS,
} from "react-native-reanimated";
import { Gesture, GestureDetector } from "react-native-gesture-handler";

export function SwipeToDismiss({
  onDismiss,
  children,
}: {
  onDismiss: () => void;
  children: React.ReactNode;
}) {
  const translateX = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((e) => { translateX.value = e.translationX; })
    .onEnd((e) => {
      if (Math.abs(e.translationX) > 120) {
        translateX.value = withTiming(e.translationX > 0 ? 500 : -500, { duration: 200 });
        runOnJS(onDismiss)();
      } else {
        translateX.value = withTiming(0);
      }
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={animatedStyle}>{children}</Animated.View>
    </GestureDetector>
  );
}
```

### Continuous (loading pulse)

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withRepeat,
  withSequence,
  withTiming,
} from "react-native-reanimated";
import { useEffect } from "react";

export function Pulse({ children }: { children: React.ReactNode }) {
  const opacity = useSharedValue(0.4);

  useEffect(() => {
    opacity.value = withRepeat(
      withSequence(withTiming(1, { duration: 700 }), withTiming(0.4, { duration: 700 })),
      -1,
      true
    );
  }, [opacity]);

  const style = useAnimatedStyle(() => ({ opacity: opacity.value }));

  return <Animated.View style={style}>{children}</Animated.View>;
}
```

### Value transition (animate to a derived value)

```tsx
import Animated, { useAnimatedStyle, withTiming } from "react-native-reanimated";
import { useDerivedValue } from "react-native-reanimated";

export function Progress({ value }: { value: number /* 0..1 */ }) {
  const width = useDerivedValue(() => withTiming(value * 100, { duration: 300 }));
  const style = useAnimatedStyle(() => ({ width: `${width.value}%` }));
  return <Animated.View style={[{ height: 4, backgroundColor: "#333" }, style]} />;
}
```

## Rules (worklet contract)

1. **Animation work runs on the UI thread**. The `useAnimatedStyle` body, gesture callbacks, and `withTiming` / `withSpring` calls are worklets — they cannot reference JS-thread closures unless explicitly bridged.

2. **Use `runOnJS(fn)(...)` to call back into JS** (e.g., navigation, state update) from a worklet:
   ```ts
   .onEnd(() => { runOnJS(onDismiss)(); })
   ```

3. **Never assign to `.value` during render**. Only inside event handlers, effects, or worklets.

4. **Shared values are not React state**. Reading `.value` in render is fine for initial value only; changes don't trigger re-renders by themselves.

5. **`Animated.View` only**, not `View`. Animated props need the Reanimated wrapper.

## Don't do this

- ❌ `useState` for animated values (defeats the point — re-renders every frame)
- ❌ JS-side `setInterval` to drive an animation (jank under load)
- ❌ `Animated.View` from `react-native` (legacy) when Reanimated is available
- ❌ Reading `.value` in the JSX return statement to drive props (won't update on animation; use `useAnimatedStyle` or `useAnimatedProps`)

## Constraints

- **Confirm Reanimated 4 is installed** before writing — v3 templates differ slightly (`Animated.createAnimatedComponent` semantics changed).
- **Confirm the New Architecture is enabled** in `app.json` (`"newArchEnabled": true`). Reanimated 4 requires it.
- **Don't scaffold gesture-driven animations without checking `react-native-gesture-handler`**: required. Suggest install if missing.
- **NativeWind compatibility**: `Animated.View` with `className` works in NativeWind 4 + Reanimated 4 via `cssInterop`. If the project uses NativeWind, propose `className` styling alongside `style={animatedStyle}`.

## After writing

Suggest:
- "Test on a real device — simulator animation perf is unrepresentative."
- "If the animation stutters, confirm the worklet isn't accessing JS-thread state (the warning will tell you)."
- "Layout animations (`entering`, `exiting`) work best on Fabric. On legacy arch they fall back to a JS driver."
