# Users
User keys are stored in the following format:

`user:{userId}`

## Users
An user is a Redis Hashmap with values for username, password and token and uuid and token for anonymous users. 

User:

user:{uuid}

 ├─ username: "name"

 ├─ password: "argon2-hash" 

 └─ token: "uuid"

Anonymous user:

user:{uuid}

 ├─ UUID: "uuid"

 └─ token: "uuid"


# Chats