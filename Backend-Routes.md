## HTML

* `GET /` `StaticPagesController#root`


## API Endpoints

### `users`

* `GET /api/users` - returns the user info of any posts currently shown

* `POST /api/users` - create account

* `DELETE /api/users/:id` - delete account


## `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out


## `posts`

* `GET /api/posts` - returns filtered posts 
  > (if on the home page, filtered by friends' posts)

  > (if on a user's page, filtered by only posts with wall_id === the user's id)

* `SHOW /api/posts/:id` - returns the singular post, AND posts with parent_id === the post's id

* `POST /api/posts` - creates a post

* `PATCH /api/posts/:id` - edits a post

* `DELETE /api/posts/:id` - deletes a post


## `likes`

* `POST /api/likes` - like a post

* `DELETE /api/likes/:id` - unlike a post


## `friendreqs`

* `GET /api/friendreqs` - get all pending friend requests sent and received by the current user

* `POST /api/friendreqs` - send a friend request

* `PATCH /api/friendreqs` - accept a friend request

* `DELETE /api/friendreqs/:id` - delete a friend request
