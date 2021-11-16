## Frontend Components
* `Root` (entry file)
  * `App`
    * `NavBar`
    * `Containers`
    * `Footer`

## Everyone can view
* `/` Home Page
* `/search`
  * `SearchBar`
* `/product/:productId`
  * `ProductsIndexItem`
  * `ReviewsIndex`
    * `ReviewsIndexItem`

## If logged-in
* `/reviews/new` new review
* `/reviews/edit` edit review
* `/cart/edit` update shopping cart (add/remove item(s))
* `/cart/show` show shopping cart
* `/users/:userId`
  * `UserInfo`
  * `OwnedProducts`
  * `ProductIndex`
  * `ProductIndexItem`

## If not logged-in
* `/login` 
  * `SessionForm`
* `/signup`
  * `SessionForm`