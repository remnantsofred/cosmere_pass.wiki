# Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many favorites`
* `has_many reviews`

## `classes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `name`          | string        | not null                       |
| `type`          | string        | not null                       |
| `description`   | text          | not null                       |
| `duration`      | integer       | not null                       |
| `location_id`   | bigint        | not null, indexed, foreign key |
| `date`          | datetime      | not null                       |
| `start_time`    | datetime      | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `location_id` references `location`
* `belongs_to location`
* `has_many reviews`
* `has_many reservations`
* `has_many favorites`

## `reservations`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `user_id`       | bigint        | not null, indexed, foreign key |
| `class_id`      | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

_* joins table_
* `user_id` references `users`
* `class_id` references `class`
* index on `[:class_id, :user_id], unique: true`
* `belongs_to class`
* `belongs_to user`

## `locations`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `name`          | string        | not null              |
| `description`   | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* `has_many classes`
* `has_many reviews`

## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `class_id`      | bigint        | not null, indexed, foreign key |
| `reviewer_id`   | bigint        | not null, indexed, foreign key |
| `location_id`   | bigint        | not null, indexed, foreign key |
| `description`   | text          | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `reviewer_id` references `users`
* `class_id` references `class`
* `location_id` references `location`
* `belongs_to class`
* `belongs_to user`
* `belongs_to location`

## `favorites`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `user_id`       | bigint        | not null, indexed, foreign key |
| `class_id`      | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

_* joins table_
* `user_id` references `users`
* `class_id` references `class`
* index on `[:class_id, :user_id], unique: true`
* `belongs_to class`
* `belongs_to user`
