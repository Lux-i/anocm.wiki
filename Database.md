# Users
## User Key Format
User keys are stored in the following format:

`user:{userId}`

## User Data Structure

Users in this system are represented as Redis hashes.  
Each user has a unique ID and is stored with attributes such as username, hashed password, token, and optional TTL (for anonymous users). Each user has a chatList Array with all the chats they are in.


User:
  ```plaintext
user:{uuid}
 ├─ username: "name"
 ├─ password: "argon2-hash" 
 ├─ token: "uuid"
 └─ chatList: []
  ```
Anonymous user:
  ```plaintext
user:{uuid}
 ├─ UUID: "uuid"
 ├─ token: "uuid"
 └─ chatList: []
  ```

# Chats

Each chat consists of three main components, each stored as a separate Redis hash:

---

### 1: `chat:{chatId}:users`
- **Purpose:** Maps users to their roles within the chat (`admin` or `member`).
- **Structure:**  
  Redis Hash where keys are user IDs and values are their roles. Anonymous Users are deleted automatically after their own respective ttl expires. In private chats (Chats with 2 users) both users have the admin role.

Example:
  ```plaintext
  chat:{chatId}:users
  ├─ user1-uuid : "admin"
  └─ user2-uuid : "admin"
  ```

### 2: `chat:{chatId}:settings`
- **Purpose:** Stores chat-specific settings that control message behavior (like TTL).
- **Structure:** 

Redis Hash:
- **defaultMessageTTL:** Default time-to-live for messages (in seconds)
- **minMessageTTL:** Minimum allowed TTL
- **maxMessageTTL:** Maximum allowed TTL

Example:

```plaintext
chat:{chatId}:settings
 ├─ defaultMessageTTL : "600"
 ├─ minMessageTTL : "60"
 └─ maxMessageTTL : "3600"
  ```

### 3: `chat:{chatId}:messages`
- **Purpose:** Holds all messages sent in the chat, stored by timestamp.
- **Structure:** 

Redis Hash:
- **Key:** timestamp (as string)
- **Value:** JSON string containing sender ID and message content
- **TTL:** Each message can have a specific TTL. If no TTL is specified, defaultMessageTTL is applied.

Example:

```plaintext
chat:{chatId}:messages
 ├─ 1718889600000 : '{"senderID":"user1-uuid","content":"Hello!"}'
 └─ 1718889660000 : '{"senderID":"user2-uuid","content":"Hi there!"}'
  ```



