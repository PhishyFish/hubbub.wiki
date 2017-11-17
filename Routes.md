# Routes

## Front-End Routes
* `/login`
* `/register`
* `/channels/@me` - direct messages, friends list, homepage
* `/channels/@me/:channelId` - direct message thread
* `/channels/:serverId` - server
* `/channels/:serverId/:channelId` - text channel

## API Endpoints
### `users`
* `GET /api/users` - returns user for search feature
* `POST /api/users` - signs up new user

### `servers`
* `GET /api/servers` - returns relevant servers (filtered by `data`/`params`)
* `GET /api/servers/:id` - returns a server
* `POST /api/servers/` - creates a server
* `PATCH /api/servers/:id` - edits a server
* `DELETE /api/servers/:id` - removes a server

### `channels`
* `GET /api/channels` - returns relevant channels (filtered by `data`/`params`)
* `GET /api/channels/:id` - returns a channel
* `POST /api/channels/` - creates a channel
* `PATCH /api/channels/:id` - edits a channel
* `DELETE /api/channels/:id` - removes a channel

### `messages`
* `GET /api/messages` - returns relevant messages (filtered by `data`/`params`)
* `GET /api/messages/:id` - returns a message
* `POST /api/messages/` - creates a message
* `PATCH /api/messages/:id` - edits a message
* `DELETE /api/messages/:id` - removes a message