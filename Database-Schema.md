## `Users`

| Column Name     | Data Type | Details                   |
| --------------- |:---------:| -------------------------:|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Server`

| Column Name | Data Type | Details                        |
| ----------- |:---------:| ------------------------------:|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `name, unique: true`
* index on `user_id`
* `user_id` references `Users`

## `Message`

| Column Name | Data Type | Details                        |
| ----------- |:---------:| ------------------------------:|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| server_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `[author_id, server_id]`
* `author_id` references `Users`
* `server_id` references `Server`

## `Channel`

| Column Name | Data Type | Details                        |
| ----------- |:---------:| ------------------------------:|
| id          | integer   | not null, primary key          |
| name        | string    | not null, indexed, unique      |
| type        | string    | not null                       |
| server_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `name, unique: true`
* index on `server_id`
* `server_id` references `Server`

## `Direct_Message`

| Column Name | Data Type | Details                        |
| ----------- |:---------:| ------------------------------:|
| body        | text      | not null                       |
| user_id_1   | integer   | not null, indexed              |
| user_id_2   | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on `[user_id_1, user_id_2], unique: true`
