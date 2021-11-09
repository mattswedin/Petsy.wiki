# Petsy Database

# `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

# `reviews`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `body`       | string    | not null                  |
| `author_id`  | integer   | not null, indexed, unique |
| `title`      | string    | not null                  |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- `author_id` references `users`
- index on `author_id`

# `categories`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `body`       | string    | not null                  |
| `title`      | string    | not null.                 |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

# `comments`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `body`       | string    | not null                  |
| `author_id`  | integer   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- `author_id` references `users`
- index on `author_id`

# `pets`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `name`       | string    | not null                  |
| `owner_id`   | integer   | not null, indexed, unique |
| `color`      | string    | not null                  |
| `class`      | string    | not null                  |
| `species`    | string    | not null                  |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- `owner_id` references `users`
- index on `owner_id`

# `petlikes`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `user_id`    | integer   | not null, indexed, unique |
| `pet_id`     | integer   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- `user_id` references `users`
- `pet_id` references `pets`
- index on `user_id, pet_id`

# `carts`

| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `user_id`    | integer   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

- `user_id` references `users`
- index on `user_id`
