# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information for search
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update user information

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `messages`
<!-- * `GET /api/messages` - returns relevant messages in search (bonus) -->
* `POST /api/message` - create message
* `DELETE /api/messages/:id` - delete message
* `PATCH /api/messages/:id` - update message

### `chats`
* `POST /api/chats` - create chat
* `PATCH /api/chats/:id` - update chat (only for type=channel, admin=current_user)
* `DELETE /api/chats/:id` - delete chat (only for type=channel, admin=current_user)
<!-- ### `workspaces`
* `GET /api/workspaces` - browse all workspaces; association to channels, DMs, messages -->

### `reactions` (bonus)
* `POST /api/reactions` - create reaction/add emoji to a message
* `DELETE /api/reactions/:id` - remove reaction/emoji from a message