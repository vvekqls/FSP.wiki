## Users
|   column name | data type | details                   |
|-------------- |-----------|---------------------------|
| `id`            | integer   | not null, primary key |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `session_token` | string    | not null, indexed, unique |
| `password digest`| string  | not null, 
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## Properties
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id `           | integer   | not null, primary key          |
| `price`         | integer   | not null                       |
| `owner_id`      | integer   | not null, indexed, foreign key |
| `address`       | string    | not null                       |
| `latitude`      | float     | not null                       |
| `longitude`     | float     | not null                       |
| `beds`          | integer   | not null                       |
| `baths`         | integer   | not null                       |
| `sale`          | boolean   | not null                       |
| `rent`          | boolean   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `owner_id` references `users`
* index on [:owner_id], unique true
 
## Saves
|   column name | data type | details                   |
|-------------- |-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `owner_id`   | integer   | not null, index          |
| `property_id`         | string    |  not null, index                          |
| `image_content_type` | string    |                      |

* `owner_id` reference `users`
* `property_id` reference `properties`
* index on [:owner_id], unique true
* index on [:property_id], unique true