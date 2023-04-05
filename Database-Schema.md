# Database Schema

## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many items`
+ `has_many cart_items`
+ `has_many reviews`

## `items`
| **column name** | **data type** | **details**               |
|-----------------|---------------|-----------------------    |
| `id`            | bigint        | not null, primary key     |
| `name`          | string        | not null, indexed, unique |
| `type`          | string        | not null                  |
| `price`         | float         | not null                  |
| `description`   | text          | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |
+ index on `name, unique: true`
+ `has_many cart_items`
+ `has_many reviews`

## `cart_items`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `quantity`      | integer       | not null                       |
| `user_id`       | bigint        | not null, indexed, foreign key |
| `item_id`       | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
+ `user_id` references `users`
+ `item_id` references `items`
+ index on `[:cart_id, :item_id], unique: true`
+ `belongs_to user`
+ `belongs_to item`


## `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | bigint        | not null, primary key          |
| `rating`        | integer       | not null                       |
| `body`          | text          |                                |
| `commenter_id`  | bigint        | not null, indexed, foreign key |
| `item_id`       | bigint        | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
+ `commenter_id` references `users`
+ `item_id` references `items`
+ index on `[:commenter_id, :item_id], unique: true`
+ `belongs_to user`
+ `belongs_to item`