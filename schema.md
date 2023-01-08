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
* `has_many lesson_dates through reservations`
* `has_many favorite_classes through favorites`

## `lessons`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `title`         | string        | not null                       |
| `lesson_type`   | integer       | not null                       |
| `description`   | text          | not null                       |
| `location_id`   | bigint        | not null, indexed, foreign key |
| `max_capacity`  | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `location_id` references `location`
* `belongs_to location`
* `has_many lesson_dates`
* `has_many reviews`
* `has_many reservations through lesson_dates`
* `has_many favorites`

## `reservations`
| **column name**      | **data type** | **details**                    |
|----------------------|---------------|--------------------------------|
| `id`                 | bigint        | not null, primary key          |
| `student_id`         | bigint        | not null, indexed, foreign key |
| `lesson_date_id`     | bigint        | not null, indexed, foreign key |
| `created_at`         | datetime      | not null                       |
| `updated_at`         | datetime      | not null                       |

_* joins table_
* `student_id` references `users`
* `lesson_date_id` references `lesson_date`
* index on `[:lesson_date_id, :user_id], unique: true`
* `belongs_to lesson_date`
* `belongs_to lesson through lesson_dates`
* `belongs_to student`

## `lesson_dates`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `lesson_id`     | bigint        | not null, indexed, foreign key |
| `start_time`    | datetime      | not null                       |
| `end_time`      | datetime      | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* `lesson_id` references `lesson`
* `belongs_to lesson`
* `has_many reservations`

## `locations`
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `location_name` | string        | not null              |
| `description`   | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* `has_many lessons`
* `has_many reviews`
* `has_many lesson_dates through lessons`

## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `lesson_id`     | bigint        | not null, indexed, foreign key |
| `reviewer_id`   | bigint        | not null, indexed, foreign key |
| `rating`        | integer       | not null                       |
| `body`          | text          | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

_* joins table_
* `reviewer_id` references `users`
* `lesson_id` references `lesson`
* index on `[:lesson_id, :reviewer_id], unique: true`
* `belongs_to lesson`
* `belongs_to reviewer`
* `belongs_to location through lessons`

## `favorites`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `student_id`    | bigint        | not null, indexed, foreign key |
| `lesson_id`     | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

_* joins table_
* `student_id` references `users`
* `lesson_id` references `lesson`
* index on `[:lesson_id, :user_id], unique: true`
* `belongs_to lesson`
* `belongs_to user`

