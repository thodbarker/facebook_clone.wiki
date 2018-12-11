# Backend Routes

## HTML

* `GET / StaticPagesController#root`. 

## API Endpoints

### `users`

`GET /api/users/:id` - returns a user profile information.  
`POST /api/users` - sign up. 

### `session`

`POST /api/session` - log in.  
`DELETE /api/session` - log out. 

### `posts`

`GET /api/posts` - returns posts filtered by what is visible to current user. Also returns all comments on post.  
`POST /api/posts` - creates a post.   
`PATCH /api/posts/:id` - edit a post.   
`DELETE /api/posts/:id` - deletes a post.  

### `comments` 
`POST /api/:id/comment` - creates a comment on specified element (post/picture/comment).  
`DELETE /api/:id/comment/:comment_id` - deletes specified comment from specified element.   

### `friendships`

`GET /api/friends` - returns all friends of the specified user.   
`POST /api/friends` - adds specified friend (accepting friend request).  

### `friend requests`

`GET /api/friend_requests` - returns all friend requests sent to the current user.   
`POST /api/friend_request` - sending friend request to specified user.  
`DELETE /api/friend_request` - says no to friend request. 
