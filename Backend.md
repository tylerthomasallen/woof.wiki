# Backend Routes

## HTML
  * `GET / StacticPagesController#root`

## API Endpoints

### `users`
  * `POST /api/users` - sign up
  * `GET /api/users` - returns the user information for profile page
### `session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout
### `businesses`
  * `GET /api/dog` - returns relevant businesses
  * `GET /api/dog/:id` - returns business
### `reviews`
  * `GET /api/reviews` - returns relevant reviews
  * `GET /api/reviews/:id` - returns review
  * `POST /api/reviews/` - creates a review
  * `PATCH /api/reviews:id` - edit a review
  * `DELETE /api/reviews/:id` - remove a review