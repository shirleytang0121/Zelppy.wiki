## `users`
| Column Name     | Data Type | Info                    |
|-----------------|-----------|-------------------------|
| `id`              | integer   | not null, primary key   |
| `email`           | string    | not null, unique, index |
| `last name`       | string    | not null                |
| `first name`      | string    | not null                |
| `password_digest` | string    | not null                |
| `session_token`   | string    | not null, unique, index |
| `birthday`        | datetime  |                         |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

## `business`