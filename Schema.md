## Users
|   column name | data type | details                   |
|-------------- |-----------|---------------------------|
| id            | integer   | not null, primary key |
| username      | string    | not null, indexed, unique |
| email         | string    | not null, indexed, unique |
| session_token | string    | not null, indexed, unique |
| password digest| string  | not null, 
| created_At    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Properties
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| price         | integer   | not null                       |
| property type | string    | not null                       |
| year          | integer   |                                |
| sqt/ft        | integer   | not null                       |
| owner_id      | integer   | not null, indexed, foreign key |
| address       | string    |                                |
| city          | string    |                                | 
| latitude      | float     |                                |
| longitude     | float     |                                |
| details       | text      | not null                       |
| bed room      | integer   |                                |
| bath room     | integer   |                                |
| sale          | boolean   | not null                       |
| rent          | boolean   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* owner_id references users
* index on [:owner_id], unique true
 
## Saves
|   column name | data type | details                   |
|-------------- |-----------|---------------------------|
| id            | integer   | not null, primary key     |
| owner_id   | integer   | not null, index          |
| property_id         | string    |  not null, index                          |
| image content type | string    |                      |

* owner id reference users
* property id reference properties
* index on [:owner_id], unique true
* index on [:property_id], unique true