# Backend Routes

## HTML

* `GET / StaticPagesController#root`. 

## API Endpoints

### `users`

`GET /api/users` - returns the user profile information.  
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
`DELETE /api/:id/comment/:commentId` - deletes specified comment from specified element.   

### `friends`

`GET /api/:userId/friends` - returns all friends of the specified user.   
`POST /api/:userId/friends` - adds specified friend (accepting friend request).  

### `friend requests`

`GET /api/friendrequests` - returns all friend requests sent to the current user.   
`POST /api/:userId/friendrequest` - sending friend request to specified user.  

### `likes` 

`POST /api/:postId/like` - Adds a like to the specified post.
