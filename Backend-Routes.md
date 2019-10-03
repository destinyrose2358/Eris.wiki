# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `user`
* `GET /api/users` - returns the user information of the active server
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `servers`
* `GET /api/servers` - returns the servers that current user belongs to
* `POST /api/servers` - create new server
* `DELETE /api/servers/:serverId` - deletes a server that is owner by the current user
### `channels`
* `GET /api/servers/:serverId/channels` - returns the channels that belongs to a server
* `POST /api/servers/:serverId/channels` - create new channel
* `DELETE /api/servers/:serverId/channels/:channelId` - deletes a channel from a server
### `messages`
* `GET /api/servers/:serverId/channels/:channelId/messages` - returns the messages from a channel
* `POST /api/servers/:serverId/channels/:channelId/messages` - create new message
* `PATCH /api/servers/:serverId/channels/:channelId/messages/:messageId` - edits a message
* `DELETE /api/servers/:serverId/channels/:channelId/messages/:messageId` - deletes a message