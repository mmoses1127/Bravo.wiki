## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `profile_pic`     | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many rides`
* `has_many followed_riders`
* `has_many followers`

## `rides`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `date_time`       | datetime  | not null                  |
| `title`           |   string  | not null, indexed         |
| `description`     |   string  |                           |
| `athlete_id`      | bigint    | not null, indexed, foreign_key     |
| `distance`        | bigint    | not null                  |
| `moving time`     | time      | not null                  |
| `elevation`       | bigint    | not null                  |
| `GPX file `       | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `athlete_id` references `users`
* `belongs_to athlete`
* `has_many kudos`
* `has_many comments`

## `follows`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `follower_id`     | bigint    | not null, indexed, indexed, foreign_key |
| `followed_id`     | bigint    | not null, indexed, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `follower_id` references `users`
* `followed_id` references `users`
* index on `[follower_id, followee_id]`, `unique true`
* `belongs_to follower`
* `has_one followed`

## `kudos`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `giver_id`        | bigint    | not null, indexed, indexed, foreign_key |
| `ride_id`         | bigint    | not null, indexed, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `giver_id` references `users`
* `receiver_id` references `users`
* index on `[giver_id, ride_id]`, `unique true`
* `belongs_to ride`
* `has_one giver`

## `comments`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `body`            | string    | not null                  |
| `commenter_id`    | bigint    | not null, indexed, foreign_key |
| `ride_id`         | bigint    | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `commenter_id` references `users`
* `ride_id` references `rides`
* `belongs_to ride`
* `has_one commenter`


## `routes`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `creator_id`      | bigint    | not null, indexed, foreign_key |
| `title`           |   string  | not null, indexed         |
| `description`     |   string  |                           |
| `distance`        | bigint    | not null                  |
| `moving time`     | time      | not null                  |
| `elevation`       | bigint    | not null                  |
| `GPS track`       | ?         | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `creator_id` references `users`
* `belongs_to creator`
* `has_many subscribers`


## `segments`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `creator_id`      | bigint    | not null, indexed, foreign_key |
| `title`           |   string  | not null, indexed         |
| `description`     |   string  |                           |
| `leaderboard_id`  |   bigint  | not_null, indexed, foreign_key                  |
| `distance`        | bigint    | not null                  |
| `moving time`     | time      | not null                  |
| `elevation`       | bigint    | not null                  |
| `GPS track`       | ?         | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* `creator_id` references `users`
* `belongs_to creator`
* `has_many subscribers`
* `has_one leaderboard`

## `leaderboards`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `segment_id`      | bigint    | not null, indexed, indexed, , unique, foreign_key |
| `leader_id`          |   bigint  |  indexed, foreign_key               |
| `second_place_id`    | bigint    | indexed, foreign_key                  |
| `second_place_id`    | bigint    | indexed, foreign_key                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


* `segment_id` references `segments`
* `belongs_to segment`
* `has_one leaderboard`
* `has_one leader`
* `has_one second_place`
* `has_one third_place`
* `leader` references `users`
* `second_place` references `users`
* `third_place` references `users`