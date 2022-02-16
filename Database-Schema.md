# Schema

## `users`
| **column_name**   | **data_type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `display_name`    | string        | not null                  |
| `title`           | string        |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `workspaces`
| **column_name** | **data_type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null, indexed     |
| `admin_id`      | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
- `admin_id` refers to `users` table

## `user_workspace_joins`
| **column_name** | **data_type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `user_id`       | integer       | not null, foreign key |
| `workspace_id`  | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
- joins table between users and workspaces
- user can belong to many workspaces
- workspaces can have many users

## `messages`
| **column_name**     | **data_type** | **details**             |
|---------------------|---------------|-------------------------|
| `id`                | integer       | not null, primary key   |
| `body`              | text          | not null                |
| `sender_id`         | integer       | not null, foreign key   |
| `channel_id`        | integer       | not null, foreign key   |
| `direct_message_id` | integer       | not null, foreign key   |
| `created_at`        | datetime      | not null                |
| `updated_at`        | datetime      | not null                |