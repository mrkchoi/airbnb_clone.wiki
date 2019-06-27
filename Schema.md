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
| title         | string          | not null, indexed, unique |
| description   | text            | not null                  |
| num_guests    | integer         | not null, indexed         |
| type          | string          | not null, indexed         |
| beds          | integer         | not null, indexed         |
| baths         | integer         | not null, indexed         |
| price         | float           | not null, indexed         |
| amenities_ids | array (integer) | not null                  |
| created_at    | datetime        | not null                  |
| updated_at    | datetime        | not null                  |

