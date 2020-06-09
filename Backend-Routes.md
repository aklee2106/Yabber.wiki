# Backend Routes

## HTML 

* `GET`/ `StaticPagesController#root`

## API Endpoints

### `users`
* `GET/api/users` - returns all users/employees part of the Yammer network
* `POST/api/users` - sign up

### `session`
* `POST/api/session` - log in 
* `DELETE/api/session` - log out

### `posts`
* `GET/api/groups/:group_id/posts` - returns all posts filtered by the group user is in
* `GET/api/posts/:id` - returns a specific post
* `POST/api/groups/:group_id/post/` - creates a post (to a specific group)
* `PATCH/api/posts/:id` - edit a post
* `DELETE/api/posts/:id` - remove a post

### `groups`
* `GET/api/groups` - returns all groups
* `POST/api/groups` - creates a group
* `PATCH/api/groups/:id` - edits a group
* `DELETE/api/groups/:id` - deletes a group

### `likes`
* `POST/api/posts/:post_id/likes` - like a post
* `DELETE/api/posts/:post_id/likes` - unlike a post