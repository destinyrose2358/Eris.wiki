# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `user`
* `GET /api/users` - returns the current user's profile data
* `GET /api/users/:servedId` - returns the user information of the active server
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `servers`
* `GET /api/servers` - returns the servers that current user belongs to
* `GET /api/servers/:serverId` - returns server with id belonging to the current user
* `POST /api/servers` - create new server
* `DELETE /api/servers/:serverId` - deletes a server that is owner by the current user
### `channels`
* `GET /api/servers/:serverId/channels` - returns the channels that belongs to a server
* `POST /api/servers/:serverId/channels` - create new channel
* `DELETE /api/channels/:channelId` - deletes a channel
### `messages`
* `GET /api/channels/:channelId/messages` - returns the messages from a channel
* `POST /api/channels/:channelId/messages` - create new message
* `PATCH /api/messages/:messageId` - edits a message
* `DELETE /api/messages/:messageId` - deletes a message