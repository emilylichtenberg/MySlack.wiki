# Schema

## `users`
| **column_name**   | **data_type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `display_name`    | string        | not null                  |
| `title`           | string        |                           |
| `status`          | string        |                           |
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

## `channels`
| **column_name** | **data_type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | text          | not null, indexed     |
| `description`   | string        |                       |
| `private`       | boolean       | not null              |
| `admin_id`      | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

## `direct_messages`
| **column_name** | **data_type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
- `direct_messages` can be between 2 and 9 users

## `messages`
| **column_name**     | **data_type** | **details**           |
|---------------------|---------------|-----------------------|
| `id`                | integer       | not null, primary key |
| `body`              | text          | not null              |
| `sender_id`         | integer       | not null, foreign key |
| `message_type`      | string        | not null, indexed     |
| `message_id`        | integer       | not null, foreign key |
| `parent_message_id` | integer       | not null, foreign key |
| `created_at`        | datetime      | not null              |
| `updated_at`        | datetime      | not null              |
- `sender_id` refers to `users` table `id`
- validation on `message_type`: `channel` `direct_message`
- `message_id` refers to primary key in the message type's table
- `parent_message_id` is a self-referential foreign key used for threads in bonus
- **should message_type and message_id be moved to a separate joins table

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

## `user_location_joins`
| **column_name**     | **data_type** | **details**           |
|---------------------|---------------|-----------------------|
| `id`                | integer       | not null, primary key |
| `user_id`           | integer       | not null, foreign key |
| `direct_message_id` | integer       | foreign key           |
| `channel_id`        | integer       | foreign key           |
| `created_at`        | datetime      | not null              |
| `updated_at`        | datetime      | not null              |
- `user_id` refers to `users` table `id`
- `direct_message_id` refers to `direct_messages` table `id`
- `channel_id` refers to `channels` table `id`
- each row can have either `direct_message_id` or `channel_id` but not both

## `reactions`
| **column_name** | **data_type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `alias`         | string        | not null              |
| `user_id`       | integer       | not null, foreign key |
| `message_id`    | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
- `user_id` refers to `users` table `id`
- `message_id` refers to `messages` table `id`
