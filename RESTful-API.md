The API is split into multiple versions, currently only v1 and v2. This document will only go about the (currently) latest version, which is v2. The base url that is needed to access the api is `api/<version>/`, followed by the subroutes `user` and `chat`. Finally the specific api requests can be made.

Example url: `localhost:8080/api/v2/user/login`.


> This list contains all the API Requests for V2 that can be made, as well as the requirements, response and functionality.

# Chat Routes:
## `\newchat`
**Input**:

- userList
- ttl
- minTTL
- maxTTL
- creatorId
- creatorToken

**Response**:

- success: true
- id: chatId

or

- success: false
- error: caught error message or "Error creating Chat"

**Function**: Create a new chat

## `\getchat`
**Input**:

- chatId
- token
- userId

**Response**:

- success: true or false
- userData: chat

or

- success: false
- error: caught error message or "Missing parameters in query."

**Function**: Get chat with the given Chat-ID

## `\getChatMesages`
**Input**:

- chatId
- userId
- token

**Response**:

- success: true or false
- userData: chatMessages

or

- success: false
- error: caught error message or "Missing parameters in query."

**Function**: Get messages of the Chat with the given Chat-ID

## `\getChatSettings`
**Input**:

- chatId
- userId
- token

**Response**:

- success: true or false
- userData: chat (contains settings)

or

- success: false
- error: caught error message or "Missing parameters in query."

**Function**: Get settings of the Chat with the given Chat-ID

## `\adduser`
**Input**:

- chatId
- userId
- adminId
- adminToken

**Response**:

- success: true

or

- success: false
- error: caught error message or "Error adding User"

**Function**: Add user to the chat with the given Chat-ID

## `\remuser`
**Input**:

- chatId
- userId
- adminId
- adminToken

**Response**:

- success: true

or

- success: false
- error: caught error message or "Error removing User"

**Function**: Remove user from the chat with the given Chat-ID

## `\send_message`
**Input**:

- chatID
- senderID
- senderToken
- content
- timestamp
- ttl

**Response**:

- success: true

or

- success: false
- error: caught error message or "Sender is not in Chat!" or a response from the Database

**Function**: Send a message to the chat with the given Chat-ID

## `\getChatList`
**Input**:

- userId
- token

**Response**:

- success true
- userData: chatList

or

- success: false
- error: caught error message or "Missing parameters in query." or nothing

**Function**: Get a list of all chats where the given user is inside
***
# User Routes:

## `\newano`
**Input**:

- none required

**Response**:

- success: true
- id: clientId

or

- success: false
- error: caught error message

**Function**: Create a new anonymous user

## `\newuser`
**Input**:

- username
- password

**Response**:

- success: true
- id: userId
- userData: username

or

- success: false
- error: caught error message or "Error creating User"

**Function**: Create a new registered user

## `\login`
**Input**:

- userId_username
- password

**Response**:

- success: true
- id: userId_username
- userData. token

or

- success: false
- error: caught error message or "Error logging in"

**Function**: Log in a user (works for both registered and anonymous users)

## `\getUsers`
**Input**:

- none required

**Response**:

- success: true
- userData: users

or

- success: false
- error: caught error message

**Function**: Get all users that are not anonymous

## `\getUsername`
**Input**:

- searchUserId
- userId
- token

**Response**:

- success: true
- userData: username

or

- success: false
- error: caught error message or nothing

**Function**: Get the username of the user with the given User-ID