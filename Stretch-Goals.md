## `Add Messages`

Implement messaging feature that will allow you to scroll through friends in the right hand `<aside>` and when a friend is selected will open a small pop up with basic messaging capabilities.

Database schema for messaging feature:

## `Messages`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`object_id`     | integer   | not null, foreign key, indexed
`body`          | string    | not null

---