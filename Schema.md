## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `session_token` | string    | not null                  |
| `password_digest`| string   | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `projects`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `author_id` | integer   | not null, indexed, foreign key     |
| `description`| text     | not null              |
| `category`  | string    | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |

* `author_id` references `users`
* index on `author_id`

## `comments`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `body`      | text      | not null              |
| `author_id` | integer   | not null, indexed, foreign key     |
| `project_id`| integer   | not null, foreign key     |
| `comment_id`| integer   | foreign key
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |

* `author_id` references `users`
* `project_id` references `projects`
* index on `author_id, project_id

## `project backers`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| project_id  | integer   | not null, foreign key |
| backer_id   | integer   | not null, foreign key |
| amount      | integer   | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |

* `project_id` references `projects`
* `backer_id` references `users`