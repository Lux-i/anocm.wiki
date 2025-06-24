# WebSocket Message
WebSockets support broadcasting messages in chats, if provided with token authentification.

## Message Types
The different WebSocket message types are mainly used in the message router, to execute the right functions.

### Action
_shared/src/message.ts_
``` typescript
export enum Action {
  None = "",
  BroadcastToChat = "BroadcastToChat",
  Init = "Init",
  MessageResponse = "MessageResponse",
  DH_PUBLIC_EX = "dhpublic", //Diffie-Hellman public key exchange
  CK_EX = "chatkey", //Chat key exchange
  CK_REQ = "chatkeyreq", //Chat key request
}
```
> `MessageResponse` is the only return type and will also be ignored by the server
### Message 
_shared/src/message.ts_

``` typescript
export type WsMessage = {
  action: Action;
  content: string;
  senderID: UUID;
  senderToken?: string;
  chatID: UUID;
  timestamp: EpochTimeStamp;
};
```
> Token is now required for using WebSocket functionality, not just the senderID. There are checks in place to verify the token. Sender and chat ID are always required, as is timestamp (no explicit checks right now, but some functions will just return a general error)

### Response Content
_shared/src/message.ts_

``` typescript
export type ResponseContent = {
  success: boolean;
  message: String;
  json?: Object;
};
```
> Server response for websocket requests. 

## Functions

_server/src/modules/message/message.ts_
``` typescript
export async function broadcastToChat(message: WsMessage);
```
This will (normally) only be used from withing the REST-API, to broadcast messages to all clients in the targeted chat. The sender has to be in the chat and a valid token has to be attached for the message to broadcast. This will send the WHOLE message to the clients, since broadcast-only functionality must be supported. 

_server/src/modules/message/message.ts_
```typescript
export async function initWebsocketWithUserManager(message: WsMessage,ws: WebSocketType);
```

This uses the connection functionality of the userManager to connect a UUID to a websocket connection. The function needs the websocket that sent the init request - which is handled by the server. It is important that the websocket message has the `Action.Init` action, else the router will not ignore the message. Here only senderID and token are important, the rest can contain dummy values.

# WebSocket Manager
The WebSocket Manager is an internal helper responsible for mapping UUID's to WebSocket connections and provides utility to send messages to a specific UUID and connection checks