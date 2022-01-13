# Postgres Database Schema #

## `users` ##

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## `pups` ##

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| pup_name    | string    | not null, indexed     |
| pup_breed   | string    | not null, indexed     |
| pup_size    | string    | not null, indexed     |
| pup_gender  | string    | not null, indexed     |
| pup_age     | string    | not null, indexed     |
| pup_org     | string    | not null, indexed     |
| pup_color   | string    | not null, indexed     |


## `favorites` ##

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| pup_id      | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references `users`
* `pup_id` references `pups`