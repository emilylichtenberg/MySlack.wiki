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

### `chirps`
* `GET /api/chirps` - returns relevant chirps (filtered by `data`/`params`)
* `GET /api/chirps/:id` - returns specific chirp (along with relevant likes)
* `POST /api/chirps` - create a chirp
* `PATCH /api/chirps/:id` - edit a chirp
* `DELETE /api/chirps/:id` - delete a chirp

### `likes`
* `POST /api/likes` - like a chirp
* `DELETE /api/likes/:id` - unlike a chirp