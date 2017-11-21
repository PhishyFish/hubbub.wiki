# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `img_url`         | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `servers`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `img_url`    | string    |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `channels`
| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `name`       | string    | not null, indexed                  |
| `server_id`  | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null                           |
| `updated_at` | datetime  | not null                           |

* `server_id` references `servers`

## `messages`
| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `body`       | text      | not null                           |
| `author_id`  | integer   | not null, indexed, foreign key     |
| `channel_id` | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null                           |
| `updated_at` | datetime  | not null                           |

* `author_id` references `users`
* `channel_id` references `channels`

## `server_members`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `server_id`  | integer   | not null, indexed, foreign key |
| `channel_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `server_id` references `servers`
* `member_id` references `users`
* index on `[:server_id, :member_id], unique: true`