![Schema](https://github.com/4luckynikita/aa19-python-group-project/blob/main/practice/app/static/images/BeatRateSchema6_00002.jpg)

# **Database Schema**

## `musicians`

| column name  | data type | details                    |
|--------------|-----------|----------------------------|
| id           | integer   | not null, primary key      |
| name         | string    | not null                   |
| email        | string    | not null, unique           |
| password_hash| string    | not null                   |
| genre        | string    |                            |
| description  | text      |                            |
| image_url    | string    |                            |
| created_at   | datetime  | not null, default: `now()` |
| updated_at   | datetime  | not null, default: `now()` |

## `albums`

| column name  | data type | details                    |
|--------------|-----------|----------------------------|
| id           | integer   | not null, primary key      |
| musician_id  | integer   | not null, foreign key      |
| title        | string    | not null                   |
| release_date | date      |                            |
| description  | text      |                            |
| image_url    | string    |                            |
| created_at   | datetime  | not null, default: `now()` |
| updated_at   | datetime  | not null, default: `now()` |

* `musician_id` references `musicians` table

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
| reviewable_id    | integer   | not null                   |
| rating           | integer   |                            |
| comment          | text      |                            |
| created_at       | datetime  | not null, default: `now()` |
| updated_at       | datetime  | not null, default: `now()` |

* `user_id` references `users` table

## `users`

| column name    | data type | details                    |
|----------------|-----------|----------------------------|
| id             | integer   | not null, primary key      |
| username       | string    | not null, unique           |
| email          | string    | not null, unique           |
| password_hash  | string    | not null                   |
| first_name     | string    | not null                   |
| last_name      | string    | not null                   |
| bio            | text      |                            |
| image_url      | string    |                            |
| created_at     | datetime  | not null, default: `now()` |
| updated_at     | datetime  | not null, default: `now()` |

## `followed_musicians`

| column name   | data type | details                    |
|---------------|-----------|----------------------------|
| id            | integer   | not null, primary key      |
| user_id       | integer   | not null, foreign key      |
| musician_id   | integer   | not null, foreign key      |
| created_at    | datetime  | not null, default: `now()` |

* `user_id` references `users` table
* `musician_id` references `musicians` table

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
