## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username`
* index on `email, unique: true`
* index on `session_token, unique: true`

## servers

| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| name        | string    | not null                 |
| owner_id    | integer   | not null                 |
| invite_code | string    | not null, unique         |
| is_home     | boolean   | not null, default: false |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |
   
* `owner_id` references `users`
* index on `name`
* index on `invite_code`

## channels

| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | not null, primary key    |
| name        | string    | not null                 |
| private     | boolean   | not null, default: false |
| description | string    |                          |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

* `server_id` references `servers`
* index on `name`

## channel_servers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| channel_id  | integer   | not null              |
| server_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## messages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| author_id   | integer   | not null              |
| channel_id  | channel   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `author_id` references `users`
* `channel_id` references `channels`

## server_memberships

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| server_id   | integer   | not null              |
| nickname    | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users`
* `server_id` references `servers`

## channel_memberships

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| channel_id  | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users`
* `channel_id` references `channels`