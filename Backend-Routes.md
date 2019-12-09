# HTML

* `GET / StaticPagesController#root`

API Endpoints

###  `Users`
* `GET /api/users/:id` => return a single user information for user profile features. 
* `POST /api/users/` => used for User account creation
* `PATCH /api/users/:id/edit` => used for updating user information
* `DELETE /api/users/:id/` => used for deleting a User account

###  `Session`
* `POST /api/session/` => used for login
* `DELETE /api/session/` => used for logout

### `Events`
* `GET /api/events/` => used for getting all events
* `POST /api/events/` => used for creating a new event
* `PATCH /api/events/:id/edit` => used for updating an event's information
* `DELETE /api/events/:id` => used for deleting an event

### `Reservations`
* `GET /api/users/:participant_id/reservations` => used for getting a single user's reservations
* `GET /api/events/:event_id/reservations` => used for getting single event's reservation
* `POST /api/reservations/` => used for creating a new reservations
* `PATCH /api/reservations/:id/edit` => used for modifying a current reservation
* `DELETE /api/reservations/:id` => used for canceling a reservation

### `Reviews`
* `GET /api/events/:event_id/reviews` => used for getting single event’s reviews
* `POST /api/reservation/:reservation_id/reviews/` => used for creating a reservation review
* `PATCH /api/reviews/:id/edit` => used for updating a current review
* `DELETE /api/reviews/:id` => used for deleting a review

### `SavedEvents`
* `GET /api/users/:id/events/:id` => used for getting a user's saved events