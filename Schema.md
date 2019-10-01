# Database Schema
# `users`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id`        | integer   | not null, primary key |
| `username`  | string    | not null, indexed, unique |
| `email`     | string    | not null, indexed, unique |
| `profile_picture` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
# `memberships`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `server_id` references `servers`
# `servers`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed, unique |
| `owner_id` | integer | not null, indexed, foreign key |
| `icon` | string | not null |
| `created_at` | datetime | not null |
| `updated_at | datetime | not null |
* index on `title, unique: true`
* `owner_id` references `users`
# `channels`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `server_id` references `servers`
# `messages`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `server_id` references `servers`
# `roles`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `color` | string | not null |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `server_id` references `servers`
# `restrictions`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `channel_id` | integer | not null, indexed, foreign key |
| `role_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `channel_id` references `channels`
* `role_id` references `roles`
# `user_roles`
| column name | data type | details |
| ----------- |:---------:| ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `role_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `role_id` references `roles`