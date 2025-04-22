Websockets now support broadcasting message to a chat and adding/removing users from chats.

# Types
## Action
_src/modules/action_router/types_
``` typescript
enum Action {
    None = "",
    BroadcastToChat = "BroadcastToChat",
    AddClientToChatNoConfirm = "AddClientToChatNoConfirm",
    RemoveClientFromChatNoConfirm = "RemoveClientFromChatNoConfirm",
    MessageResponse = "MessageResponse"
}
```
> Actions are implemented as strings right now, for ease of use, but when the ui is ready it should be changed back to number. None is not really used right now, might be useful for testing purposes, but the server will just ignore it right now. `MessageResponse` is the only return type and will also be ignored by the server
## Message 
_src/modues/message/types.ts_

``` typescript
type Message = {
    action: Action,
    content: string,
    senderID: UUID,
    chatID: UUID,
    timestamp: EpochTimeStamp
}
```
> The Message type is required for different Actions that the WebSocket can take. Content might not always be a pure string, adding or removing users from chats require some json in the content. Sender and chat ID are always required, as is timestamp (no explicit checks right now, but some functions will just return a general error)

## Response Content
_src/modules/message/types.ts_

``` typescript
type ResponseContent = {
    sucess: boolean,
    message: String,
    json?: Object
}
```
> This will be returned when a valid Action was taken, optionally it could also deliver some json, but that might not be needed.

# Using Websocket

## 1. Broadcasting messages:
When broadcasting the following is expected:
``` typescript
const msg = {
action: Action.BroadcastToChat,
content: "some message",
senderID: "95be7dfb-0ed7-4e1e-a681-2ee0160e6063", // UUID of client, that has joined the same chat it wants to broadcast to
chatID: "7dd3e5b9-ff40-4c63-80a0-b541326814d5", // existing chat-UUID
timestamp: Date.now() // optional for now
```

## 2. Adding/Removing user
``` typescript
const msg = { 
action: Action.AddClientToChatNoConfirm | Action.RemoveClientFromChatNoConfirm,
content: "95be7dfb-0ed7-4e1e-a681-2ee0160e6063", // UUID of client that should be added / removed from chat
senderID: "95be7dfb-0ed7-4e1e-a681-2ee0160e6063",
chatID: "7dd3e5b9-ff40-4c63-80a0-b541326814d5", // chat the client should be added / removed from
timestamp: Date.now() // optional for now
}
```

## 3. Response
All (recognized) actions will send a response, both if they failed, and also if they succeeded. Currently no tray id supported, that could be added in the optional json part tho. Both sender and chatid will be set to the same value.

```typescript
    const msg = {
        action: Action.MessageResponse,
        content: ResponseContent,
        timestamp: Date.now(),
        senderID: senderID,
        chatID: senderID
    };
```