# StarHire WebSocket and Instant Messaging

The StarHire platform uses Socket.IO for real-time instant messaging. The backend hosts the WebSocket gateway, while the client and admin frontends connect to it as Socket.IO clients.

## Components

| Component | Responsibility |
|---|---|
| Backend `ChatMessageGateway` | Receives, broadcasts, and persists chat messages |
| Client frontend | Sends and displays messages for platform users |
| Admin frontend | Sends and displays messages for authorized administrators or recruiters |
| `ChatMessageService` | Persists received messages |
| MySQL | Stores chat and message history |

The gateway is implemented in:

```text
src/chat-message/chat-message.gateway.ts
```

## Message Flow

```text
1. User types a message
        │
2. Frontend emits "sendMessage"
        │
3. ChatMessageGateway receives the payload
        │
4. Gateway broadcasts an event named after chatId
        │
5. Connected clients receive the message
        │
6. ChatMessageService saves the message
        │
7. Future page loads retrieve the saved message through HTTP
```

The WebSocket is responsible for real-time delivery. Existing message history is loaded through the regular HTTP chat APIs.

## Connection

Both frontends connect using:

```js
const socket = io(process.env.NEXT_PUBLIC_BASE_URL);
```

The Socket.IO client connection is created when the chat page is mounted and closed when the page is unmounted.

## Events

### Client-to-server: `sendMessage`

The frontend sends a `sendMessage` event with a payload matching `CreateChatMessageDto`.

```json
{
  "userId": "10",
  "chatId": 1,
  "message": "Hello!",
  "timestamp": "2026-12-19T09:30:00.000Z",
  "isImportant": false,
  "fileURL": ""
}
```

| Field | Type | Description |
|---|---|---|
| `userId` | string | ID of the user sending the message |
| `chatId` | number | ID of the conversation |
| `message` | string | Text content |
| `timestamp` | ISO date | Message timestamp |
| `isImportant` | boolean | Whether the message is marked as important |
| `fileURL` | string | Optional attachment URL |

### Server-to-client event

The server emits the message using the chat ID as the event name:

```js
server.emit(String(chatId), payload);
```

For example, a message for chat ID `1` is emitted through the event named `"1"`. The frontend subscribes to the event for the currently selected chat.

## Important Implementation Detail

The current backend uses `server.emit()`, which broadcasts the event to all connected Socket.IO clients. It does not currently use Socket.IO rooms.

Clients filter their subscriptions by listening to the event named after the relevant `chatId`. This works for the current implementation, but a production improvement would be to use authenticated connections and Socket.IO rooms so that a message is delivered only to participants in that conversation.

## Persistence

After broadcasting the message, the gateway calls:

```ts
await this.chatMessageService.createMessage(payload);
```

This means the real-time broadcast occurs before database persistence completes. The frontend should use the HTTP chat-history endpoint as the source of truth when loading or refreshing a conversation.

## Connection Lifecycle

The gateway logs connection and disconnection events. Frontend chat pages should:

- Create one Socket.IO connection when mounted.
- Subscribe to the selected chat event.
- Remove old listeners when changing conversations.
- Close the socket when unmounted.
- Handle reconnects and connection errors in production.

## Security and Production Considerations

The current gateway configuration allows all origins:

```ts
@WebSocketGateway({
  cors: { origin: '*' },
})
```

Before production deployment, restrict WebSocket origins to the deployed client and admin domains. Authentication and authorization should also be validated on the gateway before accepting or broadcasting messages.
