# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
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
| `owner_id`   | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* `owner_id` references `users`

## `channels`
| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `name`       | string    | not null, indexed                  |
| `server_id`  | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null                           |
| `updated_at` | datetime  | not null                           |

* `server_id` references `servers`

## `direct_messages`
| column name     | data type | details                            |
|-----------------|-----------|------------------------------------|
| `id`            | integer   | not null, primary key              |
| `name`          | string    | not null, indexed                  |
| `created_at`    | datetime  | not null                           |
| `updated_at`    | datetime  | not null                           |

## `messages`
| column name        | data type | details                            |
|--------------------|-----------|------------------------------------|
| `id`               | integer   | not null, primary key              |
| `body`             | text      | not null                           |
| `author_id`        | integer   | not null, indexed, foreign key     |
| `messageable_id`   | integer   | not null, foreign key              |
| `messageable_type` | string    | not null                           |
| `created_at`       | datetime  | not null                           |
| `updated_at`       | datetime  | not null                           |

* polymorphic
* `author_id` references `users`
* index on `[:messageable_type, :messageable_id]`

## `server_members`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `server_id`  | integer   | not null, indexed, foreign key |
| `member_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `server_id` references `servers`
* `member_id` references `users`
* index on `[:server_id, :member_id], unique: true`

## `direct_message_members`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | not null, primary key          |
| `direct_message_id`  | integer   | not null, indexed, foreign key |
| `member_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `direct_message_id` references `direct_messages`
* `member_id` references `users`
* index on `[:direct_message_id, :member_id], unique: true`