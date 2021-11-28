# Postgres Database Schema

## `users`

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| `id`                  | integer   | not null, primary key     |
| `email`               | string    | not null, indexed, unique |
| `password_digest`     | string    | not null                  |
| `session_token`       | string    | not null, indexed, unique |
| `fname`               | string    | not null, indexed         |
| `lname`               | string    | not null, indexed         |
| `jobs`                | text      |                           |
| `schools`             | text      |                           |
| `current_city`        | string    |                           |
| `hometown`            | string    |                           |
| `birthday`            | datetime  | not null                  |
| `gender`              | string    |                           |
| `relationship_status` | string    |                           |
| `created_at`          | datetime  | not null                  |
| `updated_at`          | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `fname`
* index on `lname`
* all columns that allow null represent voluntary profile information


## `friendreqs`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `sender_id`  | integer   | not null, indexed, foreign key |
| `target_id`  | integer   | not null, indexed, foreign key |
| `type`   | string   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `sender_id` and `target_id` both refer to the `users` table
* index on `sender_id`
* index on `target_id`
* `accepted`'s value could be: 'pending', 'accepted', or even 'blocked' if enough time to implement blocking
* when the target of the request accepts it, the `accepted` column changes to `true`


## `posts`

| column           | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `wall_id`        | integer   | not null, indexed, foreign key |
| `author_id`      | integer   | not null, indexed, foreign key |
| `parent_post_id` | integer   | indexed, foreign key           |
| `body`           | text      | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* `wall_id` and `author_id` both refer to the `users` table
* `parent_post_id` refers to the `posts` table because posts can be nested
* index on `wall_id`
* index on `author_id`
* index on `parent_post_id`


## `likes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `post_id`     | integer   | not null, indexed, foreign key |
| `type`        | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` refers to the `users` table
* `post_id` refers to the `posts` table
* `type` corresponds to different emoji that are displayed, e.g. 0 is a thumbs up
* index on `[:user_id, :post_id], unique: true`
* index on `post_id`


## `messages`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `author_id`    | integer   | not null, indexed, foreign key |
| `recipient_id` | integer   | not null, indexed, foreign key |
| `body`         | text      | not null, indexed              |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* this was created without any knowledge of websockets so maybe this isn't quite right
* `author_id` and `recipient_id` both refer to the `users` table
* index on `author_id` 
* index on `recipient_id`
* index on `body` in order to enable searching by body text
