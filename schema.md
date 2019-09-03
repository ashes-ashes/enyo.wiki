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

index on `username`
index on `email, unique: true`
index on `session_token, unique: true`

## servers

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| owner_id    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`owner_id` references `users`
index on `name`

## channels

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| server_id   | integer   | not null              |
| description | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`server_id` references `servers`
index on `name`

## pms

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## messages

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| author_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`author_id` references `users`

## memberships

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| server_id   | integer   | not null              |
| nickname    | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`user_id` references `users`
`server_id` references `servers`

## pm_memberships

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| pm_id       | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`user_id` references `users`
`pm_id` references `pms`

## public_messagings

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| message_id  | integer   | not null, unique      |
| channel_id  | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`message_id` references `messages`
`channel_id` references `channels`

## private_messagings

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| message_id  | integer   | not null              |
| pm_id       | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`message_id` references `messages`
`pm_id` references `pms`