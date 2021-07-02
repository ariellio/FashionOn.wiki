## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user info
* `POST /api/users` - sign up user
### `session`
* `POST /api/session` - logs in user
* `DELETE /api/session` - logs out user
### `cart`
* `GET /api/cart` - returns current cart
* `POST /api/cart/:id` - adds item to cart
* `DELETE /api/cart/:id` - removes item from cart
### `items`
* `GET /api/items` - returns all items
* `GET /api/items/:id` - returns specific item
### `favorites`
* `POST /api/item/:id/favorites`
* `GET /api/favorites/`
* `DELETE /api/item/:id/favorites`
### `reviews`
* `POST /api/item/:item_id/reviews` - create a review
* `DELETE /api/item/:item_id/reviews` - delete a review
* `EDIT /aapi/item/:item_id/:review_id/edit` - edits a review
### `search`
* `GET /api/items/search?` - search for items
