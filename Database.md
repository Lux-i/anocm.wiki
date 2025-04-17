# Users
User keys are stored in the following format:

`user:{userId}`

## Anonymous Users
Anonymous users are Redis Strings. The value is a random generated UUID. This is the clientId that is used to log in. 

Example:

![grafik](https://github.com/user-attachments/assets/4ddc35e1-fe15-4b35-aaa1-e4556ad8f324)


## Users
An user is a Redis Hashmap with values for username and password. 

Example:

![grafik](https://github.com/user-attachments/assets/2be038b1-e01e-4f78-844a-47adebf54695)

# Chats