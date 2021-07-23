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

## `businesses`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `name`         | string    | not null, index       |
| `category`        | string    | not null              |
| `address`      | string    | not null              |
| `city`         | string    | not null              |
| `state`        | string    | not null              |
| `zipcode`      | integer   | not null              |
| `hours`        | string    | not null              |
| `phone number` | integer   | not null              |
| `website`      | string    |                       |
| `latitude`     | float     | not null              |
| `longitude`    | float     | not null              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

## `reviews`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `body`         | string    |     |
| `price range`      | string   |              |
| `rating`      | integer   | not null              |
| `user_id`     | integer     | not null, foreign_key             |
| `business_id`    | integer    | not null, foreign_key              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

## `Likes`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `user_id`     | integer     | not null, foreign_key             |
| `review_id`    | integer    | not null, foreign_key              |
| `created_at`      | datetime  | not null                |
| `updated_at`      | datetime  | not null                |

## `categories`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `category_name`         | string    |   not null, unique, index  |

## `business_categories`
| Column Name  | Data Type | Info                  |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `category_id`     | integer     | not null, foreign_key             |
| `business_id`    | integer    | not null, foreign_key              |



