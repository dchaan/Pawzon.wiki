## HTML
`GET / StaticPagesController#root`

## API Endpoints

### users
* `GET /api/users/:id` returns user info
* `POST /api/users` signs up a new user
* `GET /api/users/:owner_id/` shows a product that a user owns

### session
* `POST /api/session` log in
* `DELETE /api/session` log out

### products
* `GET /api/products` shows all products
* `GET /api/products/:id` shows specific product
* `GET /api/products/search` - search for products

### category
* `GET /api/:category_id` shows products under specific category

### product_reviews
* `GET /api/users/:user_id/reviews` shows all reviews by specific user
* `GET /api/products/:product_id/reviews` shows all reviews of specific product
* `POST /api/products/:product_id/reviews` post new review for specific product
* `PATCH /api/products/:product_id/reviews/:id` edits specific review for product
* `DELETE /api/products/:product_id/reviews/:id` deletes specific review for product
