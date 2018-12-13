## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`email`           | string    | not null, indexed, unique
`session_token`   | string    | not null, indexed, unique
`name`            | string    | not null, indexed
`password_digest` | string    | not null
`profile_photo`   | string    | 
`cover_photo`     | string    | 
`birthday`        | datetime  | 
`gender`          | string    | 
`job`             | string    | 
`relationship_status`| string | 
`location`        | string    |

* Index on `email, unique: true`
* Index on `session_token, unique: true`   
* Index on `name`


---

## `Friend Requests - Joins`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`requestee_id`    | integer   | not null, foreign key, indexed
`requester_id`    | integer   | not null, foreign key, indexed

* requestee is the `user` who is requested to be friends  
* requester is the `user` who is requesting  
* foreign keys point to the `users` table

---
## `Friendships - Joins`
column name     | data type | details
----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`user_one_id`    | integer   | not null, foreign key, indexed
`user_two_id`    | integer   | not null, foreign key, indexed

* foreign keys point to the `users` table

---
## `Posts`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`poster_id`       | integer   | not null, foreign key, indexed
`postee_id`       | integer   | not null, foreign key, indexed
`body`            | string    | not null

* poster is the `user` who is posting  
* postee is the `user` who has the post put on their wall  
* foreign keys point to the `users` table  

---
## `Comments`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`post_id`         | integer   | not null, foreign key, indexed
`parent_comment_id`| integer  | foreign key
`body`            | string    | not null

* `parent_comment_id` will allow you to `comment` on a `comment`. It points to another row in the `comments` table   
* `post_id` points to the `posts` table

---

# Bonus
--- 
## `Likes`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`object_id`       | integer   | not null, foreign key, indexed
`user_id`         | integer    | not null, foreign key

* `object_id` is a polymorphic association which can point to a `post` or a `comment`
* `user_id` points to the `users` table