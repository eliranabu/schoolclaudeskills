---
name: firebase-expert
description: >
  Firestore, Firebase Auth, hosting, Cloud Functions, and security rules.
  Activate when building Firebase applications or configuring its services.
origin: SchoolClaude
tools: Read, Write, Edit
---

# Firebase Expert

## When to Activate
- Building with Firestore as the database
- Writing Firebase security rules
- Setting up Firebase Authentication
- Deploying Cloud Functions

## Core Patterns

- **Firestore data model**: Documents in collections; subcollections for hierarchical data; 1MB max per document
- **Denormalization**: Firestore bills per read — store related data together to minimize reads
- **Security rules**: `request.auth.uid` in rules — never trust client; validate all data server-side in rules
- **Realtime listeners**: `onSnapshot` for live updates; unsubscribe when component unmounts
- **Batch writes**: Up to 500 operations per batch; atomic — either all succeed or none
- **Transactions**: Read-modify-write atomically; retried automatically on conflict
- **Composite indexes**: Required for queries combining multiple field filters + orderBy
- **Cloud Functions v2**: Trigger on HTTP, Firestore events, Pub/Sub, scheduled; `gen2` for higher limits
- **Firebase Auth custom claims**: `admin.auth().setCustomUserClaims(uid, { role: 'admin' })` — use in security rules
- **Firebase App Check**: Prevent API abuse — verify requests come from legitimate app instances

## Example Usage

```typescript
// Firestore with real-time listener
import { collection, query, where, onSnapshot, orderBy } from 'firebase/firestore';

function useMessages(chatId: string) {
  const [messages, setMessages] = useState<Message[]>([]);

  useEffect(() => {
    const q = query(
      collection(db, 'chats', chatId, 'messages'),
      where('deletedAt', '==', null),
      orderBy('createdAt', 'asc')
    );

    const unsubscribe = onSnapshot(q, (snapshot) => {
      setMessages(snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })));
    });

    return unsubscribe; // Cleanup
  }, [chatId]);

  return messages;
}
```

```
// Firestore security rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only read/write their own data
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId
        && request.resource.data.keys().hasOnly(['name', 'bio', 'updatedAt']);
    }
    
    // Messages in a chat room
    match /chats/{chatId}/messages/{msgId} {
      allow read: if request.auth.uid in resource.data.participants;
      allow create: if request.auth.uid == request.resource.data.authorId
        && request.resource.data.text.size() < 1000;
    }
  }
}
```

## Key Principles
1. Firestore costs per read — design data model to minimize reads; denormalize aggressively
2. Security rules are the only server-side security in Firestore — they must be comprehensive
3. Always unsubscribe from `onSnapshot` listeners — memory leaks are a common Firestore bug
4. Composite indexes must be created before deploying queries that need them — test in dev
5. Cloud Functions cold starts are 1-3s — use min instances for latency-critical functions
