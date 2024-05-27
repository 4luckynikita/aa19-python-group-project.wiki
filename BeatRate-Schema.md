# **Database Schema**

## `users`

| column name    | data type | details                    |
|----------------|-----------|----------------------------|
| id             | integer   | not null, primary key, autoincrement |
| is_musician    | boolean   | default: `false`           |
| name           | string    |                            |
| username       | string    | unique                     |
| email          | string    | not null, unique           |
| hashed_password| string    | not null                   |
| first_name     | string    |                            |
| last_name      | string    |                            |
| genre          | string    |                            |
| description    | text      |                            |
| image_url      | string    |                            |
| created_at     | datetime  | not null, default: `now()` |
| updated_at     | datetime  | not null, default: `now()` |

## `albums`

| column name  | data type | details                    |
|--------------|-----------|----------------------------|
| id           | integer   | not null, primary key      |
| user_id      | integer   | not null, foreign key      |
| title        | string    | not null                   |
| release_date | date      |                            |
| description  | text      |                            |
| image_url    | string    |                            |
| created_at   | datetime  | not null, default: `now()` |
| updated_at   | datetime  | not null, default: `now()` |

* `user_id` references `users` table

## `songs`

| column name  | data type | details                    |
|--------------|-----------|----------------------------|
| id           | integer   | not null, primary key      |
| album_id     | integer   | not null, foreign key      |
| title        | string    | not null                   |
| duration     | integer   |                            |
| image_url    | string    |                            |
| created_at   | datetime  | not null, default: `now()` |
| updated_at   | datetime  | not null, default: `now()` |

* `album_id` references `albums` table

## `reviews`

| column name      | data type | details                    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key      |
| user_id          | integer   | not null, foreign key      |
| reviewable_type  | string    | not null                   |
| album_id         | integer   | foreign key                |
| rating           | integer   |                            |
| comment          | text      |                            |
| created_at       | datetime  | not null, default: `now()` |
| updated_at       | datetime  | not null, default: `now()` |

* `user_id` references `users` table
* `album_id` references `albums` table

## `followed_musicians`

| column name   | data type | details                    |
|---------------|-----------|----------------------------|
| id            | integer   | not null, primary key      |
| user_id       | integer   | not null, foreign key      |
| musician_id   | integer   | not null, foreign key      |
| created_at    | datetime  | not null, default: `now()` |

* `user_id` references `users` table
* `musician_id` references `users` table

## `comments`

| column name | data type | details                    |
|-------------|-----------|----------------------------|
| id          | integer   | not null, primary key      |
| user_id     | integer   | not null, foreign key      |
| review_id   | integer   | not null, foreign key      |
| comment     | text      |                            |
| created_at  | datetime  | not null, default: `now()` |
| updated_at  | datetime  | not null, default: `now()` |

* `user_id` references `users` table
* `review_id` references `reviews` table