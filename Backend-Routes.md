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
* `GET /api/messages` - returns relevant messages in search (bonus)

### `workspaces`
* `GET /api/workspaces` - browse all workspaces; association to channels, DMs, messages


### `reactions` (bonus)
* `POST /api/reactions` - create reaction/add emoji to a message
* `DELETE /api/reactions/:id` - remove reaction/emoji from a message