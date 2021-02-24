# Postgres Database Schema

## `users`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `session_token, unique: true`

## `videos`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `author_id` references `users`
* index on `author_id`

## `likes`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`
* index on `[:video_id, :user_id], unique: true`

## `dislikes`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`
* index on `[:video_id, :user_id], unique: true`

## `comments`
column name | data type | details
--- |:---:| ---
`id` | integer | not null, primary key
`text` | text | not null
`user_id` | integer | not null, indexed, foreign key
`video_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `video_id` references `videos`