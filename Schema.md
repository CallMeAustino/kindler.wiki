## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null                  |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## projects

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| author_id   | integer   | not null, indexed     |
| description | text      | not null              |
| category    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## project_backers

## comments