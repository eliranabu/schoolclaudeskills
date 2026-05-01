---
name: react-native-expert
description: >
  React Native architecture, React Navigation, performance optimization, and Expo.
  Activate when building React Native mobile apps.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# React Native Expert

## When to Activate
- Building React Native cross-platform apps
- Setting up React Navigation
- Optimizing RN performance
- Choosing Expo vs bare RN workflow

## Core Patterns

- **New Architecture**: Fabric renderer + JSI — enables synchronous JS-native communication; migrate legacy apps
- **Expo workflow**: Managed (easiest) → Bare (most control) → Development builds (best of both)
- **React Navigation**: Stack, Tab, Drawer navigators; deep linking via `linking` config; type-safe routes
- **FlatList optimization**: `keyExtractor`, `getItemLayout` (fixed height), `windowSize`, `initialNumToRender`
- **Reanimated 3**: `useSharedValue`, `useAnimatedStyle` — runs on UI thread; 60/120fps animations
- **Gesture Handler**: GestureDetector API — gestures processed natively, not on JS thread
- **Image optimization**: `expo-image` or `FastImage` — progressive loading, memory caching, disk cache
- **Bundle splitting**: Metro bundler; `@expo/metro-config` for custom config; Hermes JS engine
- **Native modules**: Expo Modules API for writing native code in Swift/Kotlin; much simpler than old NativeModule API
- **OTA updates**: Expo Updates for JavaScript-only updates without App Store review

## Example Usage

```typescript
// Typed navigation setup
import { NativeStackNavigationProp } from '@react-navigation/native-stack';

type RootStack = {
  Home: undefined;
  Profile: { userId: string };
  Settings: undefined;
};

type HomeScreenProps = {
  navigation: NativeStackNavigationProp<RootStack, 'Home'>;
};

// Reanimated gesture + animation
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

function SwipeCard() {
  const translateX = useSharedValue(0);

  const gesture = Gesture.Pan()
    .onUpdate((e) => { translateX.value = e.translationX; })
    .onEnd((e) => {
      if (Math.abs(e.translationX) > 100) {
        translateX.value = withSpring(e.translationX > 0 ? 500 : -500);
      } else {
        translateX.value = withSpring(0);
      }
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }]
  }));

  return (
    <GestureDetector gesture={gesture}>
      <Animated.View style={[styles.card, animatedStyle]} />
    </GestureDetector>
  );
}
```

## Key Principles
1. Expo managed workflow is the right default — only eject when you need unsupported native code
2. All animations must run on the UI thread — JS thread animations drop frames
3. FlatList `getItemLayout` is the single biggest performance win for long lists
4. Test on real devices regularly — simulator performance is misleading
5. Metro bundler cache issues cause mysterious build failures — `npx expo start --clear` is your friend
