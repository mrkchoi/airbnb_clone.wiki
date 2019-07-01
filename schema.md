# **Database Schema**

### `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `bio`             | text      |                           |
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
| `feature_img_url`| string          | not null                       |
| `num_guests`     | integer         | not null                       |
| `type`           | string          | not null                       |
| `num_beds`       | integer         | not null                       |
| `num_baths`      | integer         | not null                       |
| `price`          | float           | not null                       |
| `host_id`        | integer         | not null, indexed, foreign key |
| `created_at`     | datetime        | not null                       |
| `updated_at`     | datetime        | not null                       |

* index on `host_id`, foreign key
* `host_id` references `users`

### `location`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `city`         | string    | not null, indexed              |
| `lat`          | float     | not null                       |
| `long`         | float     | not null                       |
| `listing_id`      | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `city`
* index on `listing_id`
* `listing_id` references `listings`

### `photos`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `url`          | string    | not null                       |
| `listing_id`      | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `listing_id`
* `listing_id` references `listings`

### `amenities`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, unique      |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

### `listings_amenities_joins`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `amenity_id`  | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `listing_id`
* index on `amenity_id`
* `listing_id` references `listings`
* `amenity_id` references `amenities`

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
| `rating`       | integer   | not null                       |
| `accuracy`     | integer   | not null                       |
| `communication`| integer   | not null                       |
| `cleanliness`  | integer   | not null                       |
| `location`     | integer   | not null                       |
| `check_in`     | integer   | not null                       |
| `value`        | text      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `user_id, foreign key`
* index on `listing_id, foreign key`
* index on `listing_id` and `user_id` (unique)
* `user_id` references `users`
* `listing_id` references `listings`

