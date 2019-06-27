## **Database Schema**

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `spots`

| column name   | data type       | details                   |
|---------------|-----------------|---------------------------|
| id            | integer         | not null, primary key     |
| title         | string          | not null, unique          |
| description   | text            | not null                  |
| num_guests    | integer         | not null, indexed         |
| type          | string          | not null, indexed         |
| beds          | integer         | not null, indexed         |
| baths         | integer         | not null, indexed         |
| price         | float           | not null, indexed         |
| amenities_ids | array (integer) | not null                  |
| created_at    | datetime        | not null                  |
| updated_at    | datetime        | not null                  |

* index on `title, unique: true`
* index on `num_guests`
* index on `type`
* index on `beds`
* index on `baths`
* index on `price`

### `location`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| neighborhood | string    | not null, indexed              |
| city         | string    | not null, indexed              |
| lat          | float     | not null                       |
| long         | float     | not null                       |
| spot_id      | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on `neighborhood`
* index on `city`
* index on `spot_id`
* `spot_id` references `spots`


### `bookings`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| start_date  | date      | not null, indexed              |
| end_date    | date      | not null, indexed              |
| listing_id  | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `start_date`
* index on `end_date`
* index on `listing_id, foreign key`
* index on `user_id, foreign key`
* `listing_id` references `spots`
* `user_id` references `users`


### `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| spot_id     | integer   | not null, indexed, foreign key |
| content     | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on `user_id, foreign key`
* index on `spot_id, foreign key`
* `user_id` references `users`
* `spot_id` references `spots`

