# Backend Routes

## HTML

* `GET / `  `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users ` - returns the user information including follower information
* `POST /api/users` - sign up

### `session` 

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`

* `GET /api/posts` - returns latest posts
* `GET /api/posts/:id` - returns a post
* `POST /api/post` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - delete a post

### `follows`

* `POST /api/follows` - follow another user
* `DELETE /api/follows/:id` - unfollow a user