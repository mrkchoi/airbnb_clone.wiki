# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* POST /api/users - Sign Up
* GET /api/users/:id - Get user details

### `session`
* POST /api/session - Log In
* DELETE /api/session - Log Out

### `listings`
* GET /api/listings - All listings (index)
* GET /api/listings/:id - Show a specific listing
* POST /api/listings - Create a new listing
* PATCH /api/listings/:id - Edit a specific listing
* DELETE /api/listings/:id - Delete a specific listing

### `bookings`
* GET /api/users/:id/bookings - Show all bookings under a specific user (index)
* POST /api/bookings - Make a booking for a listing
* PATCH /api/bookings/:id - Edit a booking
* DELETE /api/bookings/:id - Cancel a booking

### `reviews`
* GET /api/listings/:id/reviews - Show all reviews for a specific listing
* POST /api/reviews - Create a review
* DELETE /api/reviews/:id - Delete a review
