## `users`
| column name      | data type | details                  |
|------------------|-----------|--------------------------|
| `id`             | integer   | null: false, primary_key |
| `name`           | string    | null: false              |
| `email`          | string    | null: false              |
| `password_digest`| string    | null: false              |
| `session_token`  | string    | null: false              |
* `add_index :email, unique true`
* `add_index :session_token, unique true`

## `product`
| column name   | data type    | details                  |
|---------------|--------------|--------------------------|
| `id`          | integer      | null: false, primary_key |
| `product_name`| string       | null: false              |
| `description` | text         | null: false              |
| `price`       | decimal      | null: false              |
| `rating`      | float        | null: false              |
| `image_url`   | integer      |                          |
| `category`    | string       |                          |
| `category_id` | integer      |                          |
* `has_many :reviews`
* `has_many :cart_items`

## `category`
| column name    | data type | details                  |
|----------------|-----------|--------------------------|
| `id`           | integer   | null: false, primary_key |
| `category_name`| string    | null: false              |
| `product_id`   | integer   | foreign_key              |
* each product falls under specific category

## `review`
| column name  | data type | details                  |
|--------------|-----------|--------------------------|
| `id`         | integer   | null: false, primary_key |
| `title `     | string    | null: false              |
| `body. `     | text      | null: false              |
| `rating`     | integer   | null: false              |
| `comment`    | text      |                          |
| `reviewer_id`| integer   | foreign_key              |
| `product_id` | integer   | foreign_key              |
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
* order is attached to specific `cart_id`