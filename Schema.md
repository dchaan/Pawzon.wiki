## `users`
| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | null: false, primary_key             |
| email           | string    | null: false, add_index: unique: true |
| password_digest | string    | null: false                          |
| session_token   | string    | null: false, add_index: unique :true |
* add index on email, unique true
* add index on session token, unique true

## `product`
| column name | data type    | details                  |
|-------------|--------------|--------------------------|
| id          | integer      | null: false, primary_key |
| name        | string       | null: false              |
| description | text         |                          |
| SKU         | varchar(255) | null: false              |
| price       | decimal      |                          |

## `orders`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | null: false, primary_key |
| user_id     | integer   | null: false              |
| created_at  | timestamp |                          |
| cost        | decimal   |                          |
| payment_id  | decimal   |                          |