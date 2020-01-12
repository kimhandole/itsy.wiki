# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns user information (specified by `user_id`)
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `shops`
* `GET /api/shops` - returns information for all shops
* `GET /api/shops/:shopId` - returns information for a specific shop
* `POST /api/shops` - create a shop
* `PATCH /api/shops/:shopId` - edit a shop
* `DELETE /api/shops/:shopId` - delete a shop
### `products`
* `GET /api/shops/:shopId/products` - returns information for all products
* `GET /api/shops/:shopId/products/:id` - returns information for a specific product
* `POST /api/shops/:shopId/products` - create a product
* `PATCH /api/shops/:shopId/products/:id` - edit a product
* `DELETE /api/shops/:shopId/products/:id` - delete a product
### `reviews`
* `POST /api/shops/:shopId/:product_id/reviews` - create a review
* `PATCH /api/shops/:shopId/:product_id/reviews/:id` - edit a review
* `DELETE /api/shops/:shopId/:product_id/reviews/:id` - delete a review
### `cart`
* `GET /api/:user_id/cart` - returns information about the cart for a specific user
* `PATCH /api/:user_id/cart` - edit information of a cart of a specific user

Note: `reviews` does not include a `GET /api/:product_id/reviews` because the reviews for a specific product will be viewable on a product's show page. See [Sample State](https://github.com/kimhandole/Itsy/wiki/Sample-State)
