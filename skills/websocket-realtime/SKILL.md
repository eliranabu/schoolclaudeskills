---
name: websocket-realtime
description: >
  WebSocket, Socket.IO, rooms, presence, chat, and live collaboration patterns.
  Activate when building real-time features or WebSocket-based communication.
origin: SchoolClaude
tools: Read, Write, Edit
---

# WebSocket Realtime

## When to Activate
- Building real-time chat or collaboration
- Implementing live cursors or presence
- Adding real-time notifications
- Live dashboard or metrics updates

## Core Patterns

- **Socket.IO rooms**: `socket.join(roomId)` — broadcast to room with `io.to(roomId).emit()`
- **Presence tracking**: Store `{ socketId, userId, cursor }` in Map; broadcast join/leave; send current presence on join
- **Reconnection handling**: Socket.IO auto-reconnects; re-join rooms in `connect` event handler
- **Message types**: Define typed event map — `{ 'chat:message': ChatMsg; 'cursor:move': Position }`
- **Acknowledgments**: `socket.emit('msg', data, (ack) => {...})` — confirm server received message
- **Rate limiting**: Per-socket event rate limit — prevent spam; disconnect abusive sockets
- **Redis adapter**: `socket.io-redis` for multi-server deployments — routes events between instances
- **Heartbeat**: Ping/pong to detect stale connections; disconnect if no pong within 30s
- **Optimistic updates**: Update local state immediately; reconcile with server confirmation
- **Binary data**: Use `ArrayBuffer` for efficient video/audio streaming; avoid JSON for binary

## Example Usage

```typescript
// Server setup with typed events
import { Server } from 'socket.io';

interface ServerToClient {
  'chat:message': (msg: { id: string; text: string; user: string; ts: number }) => void;
  'presence:update': (users: PresenceUser[]) => void;
}

interface ClientToServer {
  'chat:message': (text: string) => void;
  'room:join': (roomId: string) => void;
}

const io = new Server<ClientToServer, ServerToClient>(httpServer, {
  cors: { origin: process.env.CLIENT_URL }
});

const presence = new Map<string, PresenceUser>();

io.on('connection', (socket) => {
  socket.on('room:join', async (roomId) => {
    socket.join(roomId);
    presence.set(socket.id, { userId: socket.data.userId, roomId });
    io.to(roomId).emit('presence:update', getRoomPresence(roomId));
  });

  socket.on('chat:message', (text) => {
    const msg = { id: crypto.randomUUID(), text, user: socket.data.userId, ts: Date.now() };
    io.to(getRoomForSocket(socket)).emit('chat:message', msg);
    saveMessage(msg); // Persist
  });

  socket.on('disconnect', () => {
    const user = presence.get(socket.id);
    presence.delete(socket.id);
    if (user) io.to(user.roomId).emit('presence:update', getRoomPresence(user.roomId));
  });
});
```

## Key Principles
1. Always persist messages — WebSocket is a transport, not storage; reconnecting users need history
2. Redis adapter is required for multiple server instances — otherwise rooms don't work across nodes
3. Rate-limit events per socket — malicious clients can flood the server
4. Optimistic updates need rollback — if server rejects, revert client state with error feedback
5. Mobile clients have unreliable connections — design for frequent reconnects gracefully
