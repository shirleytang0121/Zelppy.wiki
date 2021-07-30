# HTML
* `GET / StaticPagesController#root`
# API EndPoinds
## `users`
* `GET /api/users`
* `POST /api/users`  -sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `businesses`
* `GET /api/businesses` - returns all businesses
* `GET /api/businesses/:id` - returns the business's detail page
* `POST/api/businesses` - create new business
* `PATCH/api/businesses/:id` -update business
* `DELETE/api/businesses/:id` -remove business
## `reviews`
* `GET /api/reviews` - returns all reviews
* `POST/api/businesses` - create new review
* `PATCH/api/reviews/:id` -update review
* `DELETE/api/reviews/:id` -remove review