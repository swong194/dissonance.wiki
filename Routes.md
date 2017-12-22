Dissonance Routes

# Frontend Routes
* `/login`
* `/signup`
* `/users/:userId`
* `/friends`
* `/friends/:id`
* `/server/:id`
* `/textChannel/:textChannelId` - appropriate server would render based on textChannelId

# API Endpoints

`Users`
* `GET /api/users` - Get users for a feature
* `POST /api/users` - Create new user
* `GET /api/users/:id` - Get specific user
* `Patch /api/users/:id` - Update properties of user

`Servers`
* `GET /api/servers` - Get servers
* `POST /api/servers` - Create server
* `GET /api/servers/:id` - Get specific server
* `DELETE /api/servers/:id` - Delete specific server 
* `PATCH /api/servers/:id` - Rename Server

`TextChannels`
* `GET /api/text_channels` - Get text_channels
* `POST /api/text_channels` - Create text_channel
* `GET /api/text_channels/:id` - Get specific text_channel
* `DELETE /api/text_channels/:id` - Delete specific text_channel 
* `PATCH /api/text_channels/:id` - Rename text_channel

`Messages`
* `GET /api/messages` - Get messages
* `POST /api/messages` - Create message
* `GET /api/messages/:id` - Get specific message
* `DELETE /api/messages/:id` - Delete specific message 
