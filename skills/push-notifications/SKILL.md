---
name: push-notifications
description: >
  FCM, APNs, notification channels, deep linking, and opt-in flows.
  Activate when implementing push notifications in mobile or web apps.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Push Notifications

## When to Activate
- Setting up push notifications for mobile apps
- Building notification opt-in flows
- Implementing deep linking from notifications
- Creating notification channels and categories

## Core Patterns

- **Permission timing**: Ask for permission after user gets value — not on first app open; conversion rate 3× better
- **APNs (iOS)**: Register device token; send to APNs via HTTP/2; token rotates — always store latest
- **FCM (Android)**: Firebase Cloud Messaging; topic subscriptions for broadcast; individual tokens for personal
- **Notification payload**: `title`, `body`, `data` (custom), `badge` (iOS), `channelId` (Android) — design for 2 lines
- **Deep linking**: `data.route = '/profile/123'` — handle in notification tap listener; navigate to context
- **Android channels**: Create channels with `NotificationChannel` — required Android 8+; users can mute per channel
- **Silent notifications**: `content-available: 1` (iOS) — wake app in background for data sync without user alert
- **Scheduling**: `setTriggerNotification` for local; server-side for remote; timezone-aware scheduling
- **Rich notifications**: Images, action buttons (Reply, Mark as Read, Dismiss) — increase engagement 25%+
- **Opt-out gracefully**: Re-subscribe flow; don't stop all comms if push disabled — try email fallback

## Example Usage

```typescript
// Expo push notifications setup
import * as Notifications from 'expo-notifications';

async function registerForPushNotifications() {
  // Ask at the right moment
  const { status: existingStatus } = await Notifications.getPermissionsAsync();

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    if (status !== 'granted') return null;
  }

  const token = (await Notifications.getExpoPushTokenAsync({
    projectId: Constants.expoConfig?.extra?.eas?.projectId
  })).data;

  // Store token in your backend
  await api.post('/users/push-token', { token, platform: Platform.OS });
  return token;
}

// Handle notification tap — deep link
Notifications.addNotificationResponseReceivedListener((response) => {
  const route = response.notification.request.content.data?.route;
  if (route) router.push(route);
});

// Local scheduled notification
await Notifications.scheduleNotificationAsync({
  content: {
    title: 'Time to practice Hebrew!',
    body: "You're on a 7-day streak 🔥 Keep it up",
    data: { route: '/lesson' }
  },
  trigger: {
    hour: 18, minute: 0, repeats: true // Daily at 6pm
  }
});
```

## Key Principles
1. Permission prompt conversion doubles when shown after user first succeeds at something valuable
2. Notification copy must be personal and specific — generic "Check out new features" has low tap rate
3. Respect user's notification time preferences — sending at 3am kills engagement and trust
4. Deep links must work when app is closed, backgrounded, and foregrounded — test all three states
5. Monitor notification performance: delivery rate, open rate, opt-out rate — unsubscribes after a message = bad copy
