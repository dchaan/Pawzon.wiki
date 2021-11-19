## `users`
| column name      | data type | details                  |
|------------------|-----------|--------------------------|
| `id`             | integer   | null: false, primary_key |
| `name`           | string    | null: false              |
| `email`          | string    | null: false              |
| `password_digest`| string    | null: false              |
| `session_token`  | string    | null: false              |
| `cart_id`        | integer   | foreign_key              |
| `review_id`      | integer   | foreign_key              |
* add index on email, unique true
* add index on session_token, unique true

## `product`
| column name  | data type    | details                  |
|--------------|--------------|--------------------------|
| `id`         | integer      | null: false, primary_key |
| `product_name`       | string       | null: false              |
| `description`| text         | null: false              |
| `price`      | decimal      | null: false              |
| `category_id`| integer      | null: false              |
| `cart_id`    | integer      | foreign_key              |
| `review_id`  | integer      | foreign_key              |
* cart_id - product is in specific cart
* review_id - specific review of product

## `category`
| column name    | data type | details                  |
|----------------|-----------|--------------------------|
| `id`           | integer   | null: false, primary_key |
| `category_name`| string    | null: false              |
| `product_id`   | integer   | foreign_key              |
* each category contains specific products

## `review`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`        | integer   | null: false, primary_key |
| `rating`    | integer   | null: false              |
| `comment`   | text      |                          |
| `user_id`   | integer   | foreign_key              |
| `product_id`| integer   | foreign_key              |
| `created_at`| date      |                          |
* review is attached to specific user
* review is attached to specific product

## `history`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`        | integer   | null: false, primary_key |
| `name`      | string    | null: false              |
| `product_id`| integer   | foreign_key              |
| `user_id`   | integer   | foreign_key              |
* recently viewed product is attached to specific product
* recently viewed product is attached to specific user

## `cart`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`        | integer   | null: false, primary_key |
| `total`     | decimal   | null: false              |
| `user_id`   | integer   | foreign_key              |
| `product_id`| integer   | foreign_key              |
* cart is attached to specific user
* cart has specific product(s)

## `orders`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`        | integer   | null: false, primary_key |
| `cart_id`   | integer   | foreign_key              |
* order is attached to specific cart_id