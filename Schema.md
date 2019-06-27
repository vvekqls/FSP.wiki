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