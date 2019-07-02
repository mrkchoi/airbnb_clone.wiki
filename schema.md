# **Database Schema**

### `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `bio`             | text      |                           |
| `joined_date`             | date      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `listings`

| column name      | data type       | details                        |
|------------------|-----------------|--------------------------------|
| `id`             | integer         | not null, primary key          |
| `title`          | string          | not null, unique               |
| `description`    | text            | not null                       |
| `num_guests`     | integer         | not null                       |
| `type`           | string          | not null                       |
| `num_beds`       | integer         | not null                       |
| `num_baths`      | integer         | not null                       |
| `price`          | float           | not null                       |
| `self_check_in`          | boolean           | not null                       |
| `parking`          | boolean           | not null                       |
| `kitchen`          | boolean           | not null                       |
| `washer`          | boolean           | not null                       |
| `dryer`          | boolean           | not null                       |
| `dishwasher`          | boolean           | not null                       |
| `wifi`          | boolean           | not null                       |
| `tv`          | boolean           | not null                       |
| `bathroom_essentials`          | boolean           | not null                       |
| `bedroom_comforts`          | boolean           | not null                       |
| `coffee_maker`          | boolean           | not null                       |
| `hair_dryer`          | boolean           | not null                       |
| `location`         | string    | not null              |
| `location_description`         | text    | not null              |
| `lat`          | float     | not null                       |
| `long`         | float     | not null                       |
| `host_id`        | integer         | not null, indexed, foreign key |
| `created_at`     | datetime        | not null                       |
| `updated_at`     | datetime        | not null                       |

* index on `host_id`, foreign key
* `host_id` references `users`

### `bookings`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `check_in`    | date      | not null, indexed              |
| `check_out`   | date      | not null, indexed              |
| `num_guests`  | integer   | not null                       |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `check_in`
* index on `check_out`
* index on `listing_id, foreign key`
* index on `user_id, foreign key`
* `listing_id` references `listings`
* `user_id` references `users`


### `reviews`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `listing_id`   | integer   | not null, indexed, foreign key |
| `review`       | text    | not null                       |
| `rating`       | integer   | not null                       |
| `accuracy`     | integer   | not null                       |
| `communication`| integer   | not null                       |
| `cleanliness`  | integer   | not null                       |
| `location`     | integer   | not null                       |
| `check_in`     | integer   | not null                       |
| `value`        | integer      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `user_id, foreign key`
* index on `listing_id, foreign key`
* index on `listing_id` and `user_id` (unique)
* `user_id` references `users`
* `listing_id` references `listings`

