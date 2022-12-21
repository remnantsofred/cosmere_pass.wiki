# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - display user's account page. view upcoming lessons, past lessons, favorites.
* `PATCH /api/users/:id` - edit user account details

### `lessons`
* `GET /api/lessons` - list all lessons
* `GET /api/lessons/:id` - lesson's show page with lesson details

### `reservations`
* `GET /api/users/:id/reservations` - list users's reservations
* `POST /api/users/:id/reservations` - create a new reservation for user
* `DELETE /api/users/:id/reservations/:id` - delete an existing reservation for user

### `lesson_dates`
* `GET /api/lesson_dates` - list all lesson_dates

### `locations`
* `GET /api/locations` - list all locations
* `GET /api/locations/:id` - location's show page with lesson_dates, reviews, favorite status

### `reviews`
* `GET api/locations/:id/reviews` - list all reviews for a location
* `POST api/locations/:id/reviews` - write a new review
* `PATCH api/locations/:id/reviews/:id` - edit existing review details user wrote
*  `DELETE api/locations/:id/reviews/:id` - delete review written by user

### `favorites`
* `GET api/users/:id/favorites` - list all favorites for user
* `POST api/users/:id/favorites` - create new favorite
* `DELETE api/users/:id/favorites/:id` - unfavorite