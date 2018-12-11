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

---

## `Friend Requests - Joins`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`requestee_id`    | integer   | not null, foreign key, indexed
`requester_id`    | integer   | not null, foreign key, indexed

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

---
## `Comments`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`post_id`         | integer   | not null, foreign key, indexed
`parent_comment_id`| integer   | foreign key
`body`            | string    | not null

---

### Bonus
--- 
## `Likes`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`object_id`       | integer   | not null, foreign key, indexed
`user_id`         | integer    | not null, foreign key
