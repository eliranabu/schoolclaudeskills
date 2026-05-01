---
name: mobile-ui-patterns
description: >
  Bottom sheets, gestures, haptics, safe areas, iOS/Android UI patterns.
  Activate when building native-feeling mobile UI components.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Mobile UI Patterns

## When to Activate
- Building bottom sheets or drawers
- Implementing swipe gestures
- Adding haptic feedback
- Handling safe areas and notches

## Core Patterns

- **Bottom sheet**: Attach to bottom; draggable with snap points (25%, 50%, 75%, 100%); backdrop dismiss; keyboard avoid
- **Safe areas**: `SafeAreaView` in RN; `MediaQuery.padding` in Flutter; `env(safe-area-inset-*)` in web
- **Haptics**: Light = tap/toggle; Medium = confirmation; Heavy = error/destructive; never overuse
- **Swipe actions**: Left swipe = delete/archive; right swipe = primary positive action — platform conventions
- **Pull to refresh**: `RefreshControl` in RN; `RefreshIndicator` in Flutter; threshold 60-80px drag
- **Platform conventions**: iOS back swipe, Android back button/gesture — never override platform back behavior
- **Touch ripple**: Android shows ripple; iOS shows opacity press — use platform-appropriate feedback
- **Infinite scroll**: Trigger load at 80% scroll depth; show skeleton at bottom; prevent double-trigger
- **Tab bar placement**: iOS = bottom tab bar; Android = top tabs or bottom nav; match platform HIG
- **Modal presentation**: iOS = sheet modal slides up; Android = full screen or dialog — follow platform

## Example Usage

```typescript
// React Native bottom sheet with snap points
import BottomSheet, { BottomSheetBackdrop } from '@gorhom/bottom-sheet';

function ProductSheet() {
  const sheetRef = useRef<BottomSheet>(null);
  const snapPoints = useMemo(() => ['30%', '60%', '95%'], []);

  return (
    <BottomSheet
      ref={sheetRef}
      index={0}
      snapPoints={snapPoints}
      backdropComponent={(props) => (
        <BottomSheetBackdrop {...props} disappearsOnIndex={-1} />
      )}
      enablePanDownToClose
    >
      <BottomSheetScrollView>
        {/* Content */}
      </BottomSheetScrollView>
    </BottomSheet>
  );
}

// Safe area handling
import { useSafeAreaInsets } from 'react-native-safe-area-context';

function ScreenWithBottomNav() {
  const insets = useSafeAreaInsets();
  return (
    <View style={{ paddingBottom: insets.bottom + 60 }}>
      {/* Content not obscured by home indicator */}
    </View>
  );
}

// Haptic feedback
import * as Haptics from 'expo-haptics';

async function onSuccess() {
  await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
}

async function onButtonPress() {
  await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
}
```

## Key Principles
1. Haptics must match the action severity — wrong haptic weight feels wrong immediately
2. Safe areas are not optional — notch/island will overlap UI without them on new devices
3. Platform conventions exist for good reason — fight them only with strong user testing evidence
4. Bottom sheets must dismiss via swipe down AND backdrop tap — users expect both
5. Test on oldest supported device — modern APIs and smooth animations may not work on old hardware
