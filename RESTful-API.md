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

**Function**:

## `\getchat`
**Input**:

- chatId
- userId
- token

**Response**:

- success: true or false
- userData: chat

or

- success: false
- error: caught error message or "Missing parameters in query."

**Function**:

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

## `\getChatSettings`
**Input**:

- chatId
- userId
- token

**Response**:

- success: true or false
- userData: chat

or

- success: false
- error: caught error message or "Missing parameters in query."

**Function**:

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

**Function**:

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

**Function**:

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

**Function**:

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

**Function**:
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

**Function**:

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

**Function**:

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

**Function**:

## `\getUsers`
**Input**:

**Response**:

**Function**:
