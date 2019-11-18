## `users`

| Column Name       | Data Type | Details  |
|-------------------|-----------|----------|
| `username`        | string    | not null |
| `email`           | string    | not null |
| `location`        | string    | not null |
| `password_digest` | string    | not null |
| `session_token`   | string    | not null |
| `created at`      | datetime  | not null |
| `saved rides`     | array     | not null |

* index on `username, unique: true`.
* index on `email, unique: true`.
* a `user` has many `rides`.
* a `user` has many `reviews`.<br></br>
<br></br>

## `rides`

 Column Name   | Data Type | Details  |
|---------------|-----------|----------|
| `waypoints`   | array     | not null |
| `userId`      | integer   | not null |
| `description` | string    | not null |
| `title`       | string    | not null |
| `duration`    | string    | not null |
| `rating`      | integer   | not null |
| `title`       | string    | not null |
| `created_at`  | datetime  | not null |

* `userId` references `users`.
* a `ride` has many `reviews`.
* a `ride` has many `waypoints`.<br></br>
<br></br>

## `reviews`

| Column Name   | Date Type | Details  |
|---------------|-----------|----------|
| `rideId`      | integer   | not null |
| `userId`      | integer   | not null |
| `rating`      | integer   | not null |
| `description` | string    | not null |

* `rideId` references `rides`.
* `userId` references `users`.<br></br>
<br></br>

## `waypoints`

| Column Name   | Data Type | Details  |
|---------------|-----------|----------|
| `lat`         | integer   | not null |
| `lng`         | integer   | not null |
| `category`  | string    | not null |
| `description` | string    | not null |
| `rideId`      | integer   | not null |

* `rideId` references `rides`.
