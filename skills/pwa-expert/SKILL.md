---
name: pwa-expert
description: >
  Service Workers, Web App Manifest, offline support, and push notifications.
  Activate when building Progressive Web Apps or adding offline capability.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# PWA Expert

## When to Activate
- Converting web app to installable PWA
- Adding offline functionality
- Implementing push notifications
- Optimizing app install experience

## Core Patterns

- **Manifest required fields**: `name`, `short_name`, `start_url`, `display: standalone`, `icons` (192+512px), `theme_color`
- **Service Worker lifecycle**: Install → Activate → Fetch intercept — cache during install, clean old caches on activate
- **Cache strategies**: Cache First (static assets), Network First (API), Stale-While-Revalidate (content)
- **Workbox**: Google's library handles SW boilerplate — `registerRoute`, `CacheFirst`, `NetworkFirst`
- **Offline page**: Cache `/offline.html` during install; serve it when navigation fails
- **Background sync**: `navigator.serviceWorker.sync.register('sync-tag')` — retry failed requests when online
- **Push notifications**: Requires VAPID keys, permission prompt, `PushSubscription` stored server-side
- **Install prompt**: Capture `beforeinstallprompt` event; show custom UI; call `prompt()` on user action
- **App Shortcuts**: `shortcuts` in manifest — quick actions from long-press on icon
- **Update detection**: `registration.waiting` means new SW available — notify user to refresh

## Example Usage

```javascript
// Service Worker (sw.js) with Workbox
import { registerRoute } from 'workbox-routing';
import { CacheFirst, NetworkFirst, StaleWhileRevalidate } from 'workbox-strategies';
import { precacheAndRoute } from 'workbox-precaching';

precacheAndRoute(self.__WB_MANIFEST);

// Static assets — cache first
registerRoute(
  ({ request }) => request.destination === 'image',
  new CacheFirst({ cacheName: 'images', plugins: [new ExpirationPlugin({ maxEntries: 100 })] })
);

// API — network first with offline fallback
registerRoute(
  ({ url }) => url.pathname.startsWith('/api/'),
  new NetworkFirst({ cacheName: 'api-cache' })
);
```

```json
// manifest.json
{
  "name": "My App",
  "short_name": "App",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#0f0f1a",
  "theme_color": "#6366f1",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "shortcuts": [
    { "name": "New Post", "url": "/new", "icons": [{ "src": "/icon-new.png", "sizes": "96x96" }] }
  ]
}
```

## Key Principles
1. HTTPS is required for Service Workers — no exceptions
2. Always version cache names — changing strategy without bumping version serves stale content
3. Show a reload prompt when new SW is waiting — silent updates frustrate users
4. Maskable icons prevent ugly white circles on Android — always include `purpose: maskable`
5. Test offline mode in DevTools Network tab by checking "Offline" before testing
