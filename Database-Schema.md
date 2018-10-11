## Database Schema

## `users`

| column name      |    data type  |     details |
| ---------------- | ------------- |-------------|
| `id`             | integer       | not null, primary key
| `username`       | string        | not null, indexed, unique
| `email`          | string        | not null, indexed, unique
| `password_digest`| string        | not null
| `session_token`  | string        | not null, indexed, unique
| `created_at`     | datetime      | not null
| `updated_at`     | datetime      | not null

* index on :username, unique: true
* index on :email, unique: true
* index on :session_token, unique: true
* user will have an associated user image

## `posts`
| column name    |    data type  |     details |
| -------------  | ------------- |-------------|
| `id`           | integer       | not null, primary key
| `post_type`    | string        | not null
| `title`        | string        | 
| `body`         | text          |
| `author_id`    | integer       | not null, indexed, foreign key
| `created_at`   | datetime      | not null
| `updated_at`   | datetime      | not null

* author_id references users
* index on :author_id
* will possibly have associated attachments
* possible post_types are text, photo, quote, link, chat, audio, video

## `follows`
| column name        |    data type  |     details |
| -----------------  | ------------- |-------------|
| `id`               | integer       | not null, primary key
| `user_id`          | integer       | not null, indexed, foreign key
| `followed_user_id` | integer       | not null, indexed, foreign key
| `created_at`       | datetime      | not null
| `updated_at`       | datetime      | not null

* user_id references users 
* followed_user_id references users
* index on [:followed_user_id, :user_id], unique: true
* index on :user_id

## `likes`
| column name    |    data type  |     details |
| -------------  | ------------- |-------------|
| `id`           | integer       | not null, primary key
| `user_id`      | integer       | not null, indexed, foreign key
| `post_id`      | integer       | not null, indexed, foreign key
| `created_at`   | datetime      | not null
| `updated_at`   | datetime      | not null

* user_id references users 
* post_id references posts
* index on [:post_id, :user_id], unique: true
* index on :user_id

## `reblogs`
| column name      |    data type  |     details |
| ---------------  | ------------- |-------------|
| `id`             | integer       | not null, primary key
| `user_id`        | integer       | not null, indexed, foreign key
| `author_id`      | integer       | not null, indexed, foreign key
| `post_id`        | integer       | not null, indexed, foreign key
| `body`           | text          |
| `created_at`     | datetime      | not null
| `updated_at`     | datetime      | not null

* user_id references users
* author_id references users (the person a user is reblogging from)
* post_id references posts
* index on :user_id
* index on :author_id
* index on :post_id