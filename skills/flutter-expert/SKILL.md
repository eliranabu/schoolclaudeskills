---
name: flutter-expert
description: >
  Dart, Flutter widgets, Riverpod, GoRouter, and platform channels.
  Activate when building Flutter apps or optimizing Flutter performance.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Flutter Expert

## When to Activate
- Building Flutter cross-platform apps
- Setting up Riverpod state management
- Implementing navigation with GoRouter
- Writing platform channels for native features

## Core Patterns

- **Widget tree**: Flutter = tree of widgets; stateless vs stateful; const constructors for performance
- **Riverpod**: `Provider`, `StateNotifierProvider`, `FutureProvider`, `StreamProvider` — type-safe, testable DI
- **GoRouter**: Declarative routing; deep linking; shell routes for nested navigation; typed routes
- **BuildContext**: Never store BuildContext across async gaps — check `mounted` before using after await
- **Keys**: GlobalKey for accessing state externally; ValueKey for list items; UniqueKey for forced rebuild
- **CustomPaint**: Draw arbitrary graphics with `Canvas` API — high-performance custom UI
- **Platform channels**: `MethodChannel` for calling native iOS/Swift or Android/Kotlin code
- **Isolates**: CPU-heavy work in `Isolate.run()` — prevents UI jank; Flutter's equivalent of web workers
- **const widgets**: Mark all leaf widgets `const` where possible — huge tree rebuild optimization
- **Performance profiling**: Flutter DevTools Timeline — detect jank, measure frame timing, widget rebuilds

## Example Usage

```dart
// Riverpod counter with auto dispose
import 'package:riverpod_annotation/riverpod_annotation.dart';

@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;

  void increment() => state++;
}

// GoRouter setup
final router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/profile/:userId',
      builder: (context, state) => ProfileScreen(
        userId: state.pathParameters['userId']!,
      ),
    ),
  ],
);

// Platform channel
import 'package:flutter/services.dart';

class BatteryLevel {
  static const MethodChannel _channel = MethodChannel('com.example/battery');

  static Future<int> getBatteryLevel() async {
    final int level = await _channel.invokeMethod('getBatteryLevel');
    return level;
  }
}

// Async-safe context usage
Future<void> doAction(BuildContext context) async {
  final result = await someAsyncOperation();
  if (!context.mounted) return; // Guard against unmounted widget
  Navigator.of(context).pop(result);
}
```

## Key Principles
1. `const` constructors are free performance optimization — use them everywhere possible
2. Never use `setState` in initState before async completes — use FutureBuilder or Riverpod
3. GoRouter's `redirect` enables auth guards — cleaner than manual navigation checks
4. Riverpod replaces Provider, BLoC, and simple setState — one solution for all state needs
5. Profile first: DevTools shows which widgets rebuild unnecessarily — optimize only hot paths
