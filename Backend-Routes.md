## API Endpoints
### Users
* POST `/api/users/register` -Signing up a user
* GET `/api/users/:userId` -User Show
* PATCH `/api/users/:userId` -Updating User
* DELETE `/api/users/:userId` -Deleting User
### Session
* POST `/api/users/login` -Creating New Session for Existing User
* DELETE `/api/session` -Closing the Current Session for Existing User
### Rides
* GET `/api/rides` -Ride Index
* POST `/api/rides` -Creating New Ride
* GET `/api/rides/:rideId` -Ride Show
* PATCH `/api/rides/:rideId` -Updating Ride Details
* DELETE `/api/rides/:rideId` -Deleting Ride
### Reviews
* GET `/api/rides/:rideId/reviews/:reviewId` -Review Show
* POST `/api/rides/:rideId/reviews/:reviewId` -Creating New Ride
* PATCH `/api/rides/:rideId/reviews/:reviewId` -Updating Ride
* DELETE `/api/rides/:rideId/reviews/:reviewId` -Deleting Ride