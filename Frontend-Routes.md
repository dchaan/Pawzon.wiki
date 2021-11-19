## Frontend Components
* `Root` (entry file)
  * `App`
    * `NavBar`
    * `Containers`
    * `Footer`

## Frontend Routes
* `/` Homepage
  * `<ProductsIndex/>`
    * `<ProductsIndexItem/>`
  * `/products/:productId` specific product page
    * `<ProductsIndexItem/>`
  * `/products/:productId/reviews` specific product's reviews
    * `<ReviewsIndex/>`
      * `<ReviewsIndexItem/>`

## Protected Routes
* `/reviews/new` new review
  * `<CreateReviewForm/>`
* `/reviews/edit` edit review
  * `<EditReviewForm/>`
* `/cart/edit` update shopping cart (add/remove item(s))
  * `<CartIndex/>`
  * `<CartIndexItem/>`
* `/cart/show` show shopping cart
  * `<CartIndex/>`
* `/users/:userId` specific user page
  * `UserInfo`
  * `OwnedProducts`
    * `<ProductIndex/>`
      * `<ProductIndexItem>`

## Unprotected Routes
* `/login` login
  * `<SessionForm>`
* `/signup` signup
  * `<SessionForm>`