# Messages
## Sending a message
The WebSocket expects json data of type MessageReq:
```typescript
{
type MessageReq = {
  action: Action;
  text: String;
  chatId: UUID;
  trayId: String
};
}
```
>Where Action is the Action-Enum with values:
```typescript
enum Action {
  None = 0,
  Message = 1,
  DebugJoinChat = 2,
  DebugBroadcast = 3,
}
```
>UUID is the UUID-Type from 'crypto'

The WebSocket returns a status message containing the trayId with the following format
```typescript
type StatusMessage {
  trayId: String;
  status: Number;
  message: String;
}
```

## Receiving a message
The WebSocket returns json data with format:
```typescript
type Message = {
  action: Action;
  text: String;
  chatId: UUID;
};
```