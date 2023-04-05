## HTML

+ GET / - StaticPagesController#FrontendIndex


## API Endpoints

### `users`
+ `POST /api/users/` - sign up
+ `GET /api/users/:userId/cart_items/` - view cart items

### `session`
+ `GET /api/session/` - restore session
+ `POST /api/session/` - log in
+ `DELETE /api/session/` - log out

### `items`
+ `GET /api/items/` - returns relevant items (filtered)
+ `GET /api/items/:id` - view item details
+ `GET /api/items/:id/reviews` - returns reviews for given item

### `cart_items`
+ `POST /api/cart_items` - add an item to the cart
+ `PATCH /api/cart_items/:id` - edit quantity of cart items
+ `DELETE /api/cart_items/:id` - delete a cart item

### `reviews`
+ `GET /api/reviews/` - returns relevant reviews (filtered)
+ `POST /api/reviews/` - post a new review
+ `PATCH /api/reviews/:id/` - edit a review
+ `DELETE /api/reviews/:id/` - delete a review