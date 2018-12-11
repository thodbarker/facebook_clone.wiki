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
`birthday`        | date      | 
`gender`          | string    | 
`job`             | string    | 
`relationship_status`| string | 
`location`        | string    |

* Index on `email, unique: true`
* Index on `session_token, unique: true`

---

## `Friend Requests - Joins`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`requestee_id`    | integer   | not null, foreign key, indexed
`requester_id`    | integer   | not null, foreign key, indexed

* requestee and requester are the receiver and sender (`users`) of the request

---
## `Friendships - Joins`
column name     | data type | details
----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`user_one_id`    | integer   | not null, foreign key, indexed
`user_two_id`    | integer   | not null, foreign key, indexed

---
## `Posts`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`poster_id`       | integer   | not null, foreign key, indexed
`postee_id`       | integer   | not null, foreign key, indexed
`body`            | string    | not null

* poster and postee are the `user` who posts and the `user` whose wall is posted on.  

---
## `Comments`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`post_id`         | integer   | not null, foreign key, indexed
`parent_comment_id`| integer   | foreign key
`body`            | string    | not null

* `parent_comment_id` will allow you to `comment` on a `comment`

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
