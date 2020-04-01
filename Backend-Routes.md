## HTML
* `GET /` `StaticPagesController#root`

## API Endpoint
###  `users`
* `GET /api/users` - Returns the user information and recent activities.
* `POST /api/users` - Create a new user.
* `GET /api/users/:id` - Returns a single user's information.

### `session`
* `POST /api/session` - Sign in
* `DELETE /api/session` - Log out

### `routes`
* `GET /api/routes` - Returns all routes for logged in user.
* `GET /api/routes/:id` - Returns information for a single route.
* `POST /api/routes` - Creates a new route.
* `PATCH /api/routes/:id` - Edits an existing route.
* `DELETE /api/routes/:id` - Destroys an existing route.

### `workouts`
* `GET /api/workouts` - Returns all workouts for logged in user.
* `GET /api/workouts/:id` - Returns information for a single workout.
* `POST /api/workouts` - Creates a new workout.
* `PATCH /api/workouts/:id` - Edits an existing workout.
* `DELETE /api/workouts/:id` - Destroys an existing workout.