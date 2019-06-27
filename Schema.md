## Users
|   column name | data type | details                   |
|--------------:|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| username      | string    | not null, indexed, unique |
| email         | string    | not null, indexed, unique |
| session_token | string    | not null, indexed, unique |
| created_At    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Property
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| location      | string    | not null                       |
| price         | integer   | not null                       |
| property type | string    | not null                       |
| year          | integer   | not null                       |
| sqt/ft        | integer   | not null                       |
| owner_id      | integer   | not null, indexed, foreign key |
| Address     | varchar   | not null              |
| city        | string    | not null              |
| Zip code    | integer   | not null              |
| details     | text      | not null              |
| state       | string    | not null              |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* owner_id references users
* index on [:owner_id], unique true
 