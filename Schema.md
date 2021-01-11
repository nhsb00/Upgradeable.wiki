## users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id  `            | integer   | not null, primary key |
| `username`        | string    | not null, unique      |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null, unique      |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |
* index on `username, unique: true`
* index on `session_token, unique: true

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
* index on `user_id`
* `user_id` references `users`
* index on `category_id`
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
index on `project_id`
`project_id` references `project`

## comments
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `project_id` | integer   | not null, indexed, foreign key |
| `comment`    | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `user_id`
* `user_id` references `users`
* index on `project_id`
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

