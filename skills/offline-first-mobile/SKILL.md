---
name: offline-first-mobile
description: >
  Local-first, sync engines, conflict resolution, and SQLite for mobile.
  Activate when building offline-capable mobile apps with data sync.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Offline-First Mobile

## When to Activate
- Building apps that must work without internet
- Implementing data sync with conflict resolution
- Setting up local SQLite database
- Handling optimistic updates with rollback

## Core Patterns

- **Local-first principle**: All writes go to local DB first; sync happens asynchronously in background
- **SQLite options**: expo-sqlite (Expo), WatermelonDB (high-performance), Realm (complex graphs)
- **Sync strategy**: Client-wins, Server-wins, or Last-write-wins — choose based on data criticality
- **Conflict detection**: Include `updatedAt` timestamp and device UUID with every write — detect conflicts on sync
- **Operational transforms**: For collaborative text editing — transforms operations against concurrent changes
- **Network detection**: `NetInfo.addEventListener` — trigger sync queue flush when connection restored
- **Queue sync**: Store failed mutations in SQLite queue; retry on connectivity; idempotent mutations required
- **Optimistic updates**: Apply locally immediately; if sync fails, revert with error feedback
- **Merkle trees**: Efficient diff detection between client and server state — used by Linear, Figma
- **CRDTs**: Conflict-free replicated data types — mathematically guaranteed merge; complex to implement

## Example Usage

```typescript
// Offline queue with expo-sqlite
import * as SQLite from 'expo-sqlite';

const db = SQLite.openDatabaseSync('app.db');

// Setup sync queue
db.execSync(`
  CREATE TABLE IF NOT EXISTS sync_queue (
    id TEXT PRIMARY KEY,
    operation TEXT NOT NULL,
    payload TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    attempts INTEGER DEFAULT 0
  )
`);

// Add to sync queue instead of direct API call
function queueMutation(operation: string, payload: object) {
  db.runSync(
    'INSERT INTO sync_queue VALUES (?, ?, ?, ?, 0)',
    [crypto.randomUUID(), operation, JSON.stringify(payload), Date.now()]
  );
  // Apply optimistically to local state
  applyLocally(operation, payload);
}

// Flush queue when online
async function flushSyncQueue() {
  const pending = db.getAllSync('SELECT * FROM sync_queue ORDER BY created_at LIMIT 50');

  for (const item of pending) {
    try {
      await api.mutate(item.operation, JSON.parse(item.payload));
      db.runSync('DELETE FROM sync_queue WHERE id = ?', [item.id]);
    } catch (err) {
      db.runSync('UPDATE sync_queue SET attempts = attempts + 1 WHERE id = ?', [item.id]);
      if (item.attempts >= 3) handlePermanentFailure(item);
    }
  }
}

// Network listener
import NetInfo from '@react-native-community/netinfo';
NetInfo.addEventListener(state => {
  if (state.isConnected) flushSyncQueue();
});
```

## Key Principles
1. Local-first apps must handle the user creating data while offline for days — design for it
2. Idempotent mutations are required — sync queue will retry; double-applying must be safe
3. Show sync status to users — "Saving..." / "Saved" / "Waiting for connection" reduces anxiety
4. Conflict resolution strategy must be decided at schema design time, not after sync bugs appear
5. Test offline mode by actually disabling network, not just mocking — real conditions reveal real bugs
