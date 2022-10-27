# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed rides and for the Athlete Search feature
+ `GET /api/users/:id` - returns the user's show page with their rides and stats
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `rides`
+ `GET /api/rides` - returns relevant rides (filtered by `data`/`params`)
+ `GET /api/rides/:id` - returns ride
+ `POST /api/rides` - creates a ride
+ `PATCH /api/rides/:id` - edit a ride
+ `DELETE /api/rides/:id` - remove a ride

### `follows`
+ `POST /api/follows` - follow a user
+ `DELETE /api/follows/:id` - unfollow a user

### `kudos`
+ `POST /api/kudos` - give kudos to a ride
+ `DELETE /api/kudos` - remove kudos given to a ride

### `comments`
+ `GET /api/rides/:rideId/comments` - returns all comments for a given ride
+ `POST /api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `routes` (bonus feature)
+ `GET /api/routes` - returns relevant rides (filtered by `data`/`params`)
+ `GET /api/routes/:id` - returns a show page for a single route
+ `POST /api/routes` - creates a route
+ `PATCH /api/routes/:id` - edit a route
+ `DELETE /api/routes/:id` - remove a route