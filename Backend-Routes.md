
### `users`
+ `POST /api/users/` - sign up

### `session`
+ `GET /api/session/` - restore session
+ `POST /api/session/` - log in
+ `DELETE /api/session/` - log out

### `items`
+ `GET /api/items/` - returns relevant items (filtered)
+ `GET /api/items/:id` - product page

### `cart_items`
+ `GET /api/cart_items` - returns relevant items (filtered)
+ `POST /api/cart_items` - add an item to the cart
+ `PATCH /api/cart_items/:id` - edit quantity of cart items
+ `DELETE /api/cart_items/:id` - delete a cart item

### `reviews`
+ `GET /api/reviews/` - returns relevant reviews (filtered)
+ `POST /api/reviews/` - post a new review
+ `PATCH /api/reviews/` - edit a review
+ `DELETE /api/reviews/` - delete a review