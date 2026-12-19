# StarHire WebSocket and Instant Messaging

The StarHire backend uses NestJS WebSockets with Socket.IO to support real-time chat and instant messaging.

## Architecture

- The backend hosts the WebSocket gateway.
- The client frontend connects as a Socket.IO client.
- The admin frontend connects as a Socket.IO client.
- Messages are broadcast in real time and persisted through the chat message service.

```text
Frontend Client ──┐
                  ├── Socket.IO ──► ChatMessageGateway ──► ChatMessageService ──► MySQL
Frontend Admin ───┘
```

## Gateway

The chat gateway is located at:

```text
src/chat-message/chat-message.gateway.ts
```

The gateway currently handles connections, disconnections, and chat messages.

## Events

### `sendMessage`

Clients send a message using the `sendMessage` event.

The payload follows `CreateChatMessageDto`. Check the DTO in:

```text
src/chat-message/dto/create-chat-message.dto.ts
```

Example shape:

```json
{
  "chatId": 1,
  "message": "Hello!"
}
```

When a message is received, the backend:

1. Broadcasts the payload using the chat ID.
2. Persists the message through `ChatMessageService`.

Messages are emitted using the chat ID as the event name, so clients should subscribe to the event associated with the relevant chat.

## Connection Lifecycle

The gateway logs client connection and disconnection events. The frontend applications should clean up Socket.IO listeners when a chat page or component is unmounted to prevent duplicate subscriptions.

## CORS and Production

The WebSocket gateway currently allows all origins in its gateway configuration. Review this before production deployment and restrict allowed origins to the deployed client and admin domains.
