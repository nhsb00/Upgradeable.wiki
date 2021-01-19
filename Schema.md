## users
| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| `id  `            | integer   | not null, primary key    |
| `username`        | string    | not null, indexed, unique|
| `email`           | string    | not null, indexed, unique|
| `country`         | string    | not null                 |
| `password_digest` | string    | not null                 |
| `session_token`   | string    | not null, indexed, unique|
| `created_at`      | datetime  | not null                 |
| `updated_at`      | datetime  | not null                 |
* index on `username`, `email`, and `session_token`, `unique: true`

## category
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `category_name` | string    | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |


## project
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `category_id` | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `user_id`, and `category_id`
* `user_id` references `users`
* `category_id` references `category`

## steps
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `project_id`  | integer   | not null, indexed, foreign key |
| `step_name`   | string    | not null                       |
| `description` | string    | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `project_id`
* `project_id` references `project`

## comments
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `parent_comment_id` | integer   | indexed                        |
| `user_id`           | integer   | not null, indexed, foreign key |
| `project_id`        | integer   | not null, indexed, foreign key |
| `body`              | string    | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* index on `user_id`, `project_id`, and `parent_comment_id`
* `user_id` references `users`
* `project_id` references `project`

## follows
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `project_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `user_id`
* `user_id` references `users`
* index on `project_id`
* `project_id` references `project`

