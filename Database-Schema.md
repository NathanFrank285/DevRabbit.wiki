# **Database Schema**

## `users`

| column name    | data type   | details               |
| -------------- | ----------- | --------------------- |
| id             | integer     | not null, primary key |
| name           | string      |                       |
| username       | string      | not null, unique      |
| email          | string      | not null, unique      |
| hashedPassword | varbinary   | not null              |
| biography      | string      |                       |
| avatarUrl      | text. (url) |                       |
| created_at     | datetime    | not null              |
| updated-at     | datetime    | not null              |


## `comments`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| body        | text      | not null              |
| userId      | integer   | not null, foreign key |
| storyId     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `storyId` references `story` table

## `stories`

| column name | data type   | details               |
| ----------- | ----------- | --------------------- |
| id          | integer     | not null, primary key |
| title       | varchar(50) | not null              |
| body        | string      | not null              |
| hook        | varchar(50) | not null              |
| picture     | text(url)   |                       |
| userId      | integer     | not null, foreign key |
| created_at  | datetime    | not null              |
| updated-at  | datetime    | not null              |

* `userId` references `users` table

## `likes`

| column name | data type | details                             |
| ----------- | --------- | ----------------------------------- |
| id          | integer   | not null, primary key               |
| userId      | integer   | not null, foreign key               |
| likeableId  | integer   |                                     |
| likeableType| string    |                                     |
| created_at  | datetime  | not null                            |
| updated-at  | datetime  | not null                            |
|             |           |                                     |

* composite unique with likeableType, likeableId, and userId
* `userId` references `users` table


## `follows`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| followerId  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table
* `followerId` references `users` table
* `userId` cannot equal `followerId`
