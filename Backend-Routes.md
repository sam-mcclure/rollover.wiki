# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - Sign up
* `GET /api/users` - Returns the user information of displayed posts
* `GET /api/users/:id` - Returns all information about a single user for show page

### `session`

* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `posts`

* `GET /api/posts` - Returns relevant posts (filtered by data/params)
* `GET /api/posts` - Returns a post
* `POST /api/posts` - Creates a post
* `PATCH /api/posts/:id` - Edits a post
* `DELETE /api/posts/:id` - Deletes a post

### `follows`

* `POST /api/users/:id/follows` - Follow a user
* `DELETE /api/users/:id/follows` - Unfollow a user
* `GET /api/users/:id/follows` - Get followed users for current user


### `likes`

* `POST /api/posts/:id/likes` - Like a post
* `DELETE /api/posts/:id/likes` - Unlike a post
* `GET /api/posts/:id/likes` - Get likes for current post

### `reblogs`

* `GET /api/posts/reblogs` - Returns relevant reblogs (filtered by data/params)
* `GET /api/posts/reblogs/:id` - Returns a reblog
* `POST /api/posts/:post_id/reblogs` - Creates a reblog
* `PATCH /api/posts/:id/reblogs/:id` - Edits a reblog
* `DELETE /api/posts/:id/reblogs/:id` - Deletes a reblog
