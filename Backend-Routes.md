## HTML

+ GET / - StaticPagesController#FrontendIndex


## API Endpoints

### `users`
+ `POST /api/users/` - sign up

### `session`
+ `GET /api/session/` - restore session
+ `POST /api/session/` - log in
+ `DELETE /api/session/` - log out

### `items`
+ `GET /api/items/` - returns relevant items (filtered)
+ `GET /api/items/:id` - view item details & reviews

### `cart_items`
+ `POST /api/cart_items` - add an item to the cart
+ `PATCH /api/cart_items/:id` - edit quantity of cart items
+ `DELETE /api/cart_items/:id` - delete a cart item
+ `GET /api/users/:user_id/cart_items/` - view cart items

### `reviews`
+ `GET /api/items/:item_id/reviews/` - returns relevant reviews (filtered)
+ `POST /api/reviews/` - post a new review
+ `PATCH /api/reviews/:id/` - edit a review
+ `DELETE /api/reviews/:id/` - delete a review