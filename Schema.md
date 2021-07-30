## `users`
| Column Name     | Data Type | Info                    |
|-----------------|-----------|-------------------------|
| `id`              | integer   | not null, primary key   |
| `email`           | string    | not null, unique, indexed |
| `lastname`       | string    | not null                |
| `firstname`      | string    | not null                |
| `password_digest` | string    | not null                |
| `session_token`   | string    | not null, unique, indexed |
| `birthday`        | datetime  |                         |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |
* index on `email`, unique: true
* index on `session_token`, unique: true

## `businesses`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null, indexed       |
| `address`      | string    | not null              |
| `city`         | string    | not null              |
| `state`        | string    | not null              |
| `zipcode`      | integer   | not null              |
| `hours`        | string    | not null              |
| `phone_number` | integer   | not null              |
| `website`      | string    |                       |
| `latitude`     | float     | not null              |
| `longitude`    | float     | not null              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

* index on `name`

## `reviews`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `body`         | string    |     |
| `price_range`      | string   |              |
| `rating`      | integer   | not null              |
| `user_id`     | integer     | not null, foreign_key             |
| `business_id`    | integer    | not null, foreign_key              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

* `user_id` references users
* `buniness_id` references business

## `likes`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `user_id`     | integer     | not null, foreign_key             |
| `review_id`    | integer    | not null, foreign_key              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |
* `user_id` references users
* `review_id` references reviews

## `categories`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `category_name`         | string    |   not null, unique, indexed  |
* index on `category_name`, unique:true

## `business_categories`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `category_id`     | integer     | not null, foreign_key             |
| `business_id`    | integer    | not null, foreign_key              |
* `category_id` references categories
* `buniness_id` references business



