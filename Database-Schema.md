# **Database Schema**


## `users`

| column name      | data type   | details               |
| ---------------- | ----------- | --------------------- |
| id               | integer     | not null, primary key |
| fullname         | string      |                       |
| username         | string      | not null, unique      |
| email            | string      | not null, unique      |
| hashedPassword   | varbinary   | not null              |
| startAvailability| datetime    |                       |
| endAvailability  | datetime    |                       |
| biography        | string      |                       |
| hourlyRate       | integer     |                       |
| specialties      | array(text) |                       |
| created_at       | datetime    | not null              |
| updated-at       | datetime    | not null              |


## `tasks`

| column name    | data type | details               |
| -------------- | --------- | --------------------- |
| id             | integer   | not null, primary key |
| title          | string    | not null              |
| body           | text      | not null              |
| userId         | integer   | not null, foreign key |
| videoLink      | text      | not null              |
| requestedTime* | integer   | not null, foreign key |
| timesAvailable | timeRange | not null              |
| price          | integer   | not null              |
| created_at     | datetime  | not null              |
| updated-at     | datetime  | not null              |

*time is in 15 minute intervals


## `Reviews`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| clientId    | integer   | not null, foreign key |
| developerId  | integer   | not null, foreign key |
| title       | string    |                       |
| body        | text      | not null              |
| taskId      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |


## `Current Tasks`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| clientId    | integer   | not null, foreign key |
| developerId | integer   | not null, foreign key |
| taskId      | integer   | not null, foreign key |
| message     | text      | not null              |
| pending     | boolean   | not null              |
| completed   | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* composite unique with expertId and taskId
