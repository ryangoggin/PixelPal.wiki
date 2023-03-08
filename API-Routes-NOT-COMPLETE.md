# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Server

* A logged in user may create one of their own Server
  * `POST /api/server/:id`


## Channel

## Messages


## Emoji

* A logged in user can react or remove a reaction with an Emoji without causing a refresh/redirect.
  
  * `POST /api/~add input~/`
  * `POST /api/~add input~/`
  * `DELETE /api/~add input~/`
  * `DELETE /api/~add input~/`






## User
   * `GET /users - get all users`
   * `POST /users - create a new user`
   * `GET /users/:id - get a specific user by ID`
   * `PUT /users/:id - update a specific user by ID`
   * `DELETE /users/:id - delete a specific user by ID`

## Channel
   * `GET /channels - get all channels`
   * `POST /channels - create a new channel`
   * `GET /channels/:id - get a specific channel by ID`
   * `PUT /channels/:id - update a specific channel by ID`
   * `DELETE /channels/:id - delete a specific channel by ID`

Message
GET /messages - get all messages
POST /messages - create a new message
GET /messages/:id - get a specific message by ID
PUT /messages/:id - update a specific message by ID
DELETE /messages/:id - delete a specific message by ID

EmojiReaction
GET /emojis - get all emoji reactions
POST /emojis - create a new emoji reaction
GET /emojis/:id - get a specific emoji reaction by ID
PUT /emojis/:id - update a specific emoji reaction by ID
DELETE /emojis/:id - delete a specific emoji reaction by ID

Server
GET /servers - get all servers
POST /servers - create a new server
GET /servers/:id - get a specific server by ID
PUT /servers/:id - update a specific server by ID
DELETE /servers/:id - delete a specific server by ID

FriendList
GET /friendlists - get all friend lists
POST /friendlists - create a new friend list
GET /friendlists/:id - get a specific friend list by ID
PUT /friendlists/:id - update a specific friend list by ID
DELETE /friendlists/:id - delete a specific friend list by ID