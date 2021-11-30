## HTML
`GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` returns user info
* `POST /api/users` signs up a new user
* `GET /api/users/:owner_id/` shows a product that a user owns

### `session`
* `POST /api/session` log in
* `DELETE /api/session` log out

### `products`
* `GET /api/products` shows all products
* `GET /api/products/:id` shows specific product
* `GET /api/products/search` search for products

### `category`
* `GET /api/category/id` shows products under specific category

### `carts`
* `GET /api/carts/:id` returns specific car
* `POST /api/carts` create new cart
* `PATCH /api/carts` update cart (add/remove product(s))
* `DELETE /api/carts/:id` delete cart

### `reviews`
* `GET /api/users/:user_id/reviews` shows all reviews by specific user
* `GET /api/products/:product_id/reviews` shows all reviews of specific product
* `POST /api/products/:product_id/reviews` post new review for specific product
* `DELETE /api/products/:product_id/reviews/:id` deletes specific review for product
