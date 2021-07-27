

# Postgres Database Schema

# `users` 

| **column name**   | **data type** | **details**               |
| ----------------- | :-----------: | ------------------------- |
| `id`              |    integer    | not null, primary key     |
| `username`        |    string     | not null, indexed, unique |
| `password_digest` |    string     | not, null                 |
| `session_token`   |    string     | not null, indexed, unique |
| `created_at`      |   datetime    | not null                  |
| `updated_at`      |   datetime    | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`



# `posts`

| column name   | data type | details                                |
| :------------ | :-------: | :------------------------------------- |
| `id`          |  integer  | not null, primary key                  |
| `title`       |  string   | not null, indexed, unique              |
| `description` |   text    | not null                               |
| `user_id`     |  integer  | not null, foreign key, indexed, unique |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

* index on `[:user_id, :title], unique: true`
* `user_id` references `users` 



# `tags`

| **column name** | **data type** | **details**           |
| --------------- | :-----------: | --------------------- |
| `id`            |    integer    | not null, primary key |
| `name`          |    string     | not null, indexed     |
| `created_at`    |   datetime    | not null              |
| `updated_at`    |   datetime    | not null              |

* index on `name, unique: true`



# `tagged_posts`

| column name  | data type | details                        |
| ------------ | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `post_id`    |  integer  | not null, indexed, foreign key |
| `tag_id`     |  integer  | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `post_id` references `posts`
* index on `[:post_id, :name], unique: true`



# `follows` 

| **column name** | **data type** | **details**                    |
| --------------- | :-----------: | ------------------------------ |
| `id`            |    integer    | not null, primary key          |
| `followed_id`   |    integer    | not null, indexed, foreign key |
| `follower_id`   |    integer    | not null, indexed, foreign key |
| `created_at`    |   datetime    | not null                       |
| `updated_at`    |   datetime    | not null                       |

* `followed_id` and `follower_id` reference `users` 
* index on `[:followed_id, :follower_id], unique: true`



# `comments`

| column name  | data  type | details               |
| ------------ | :--------: | --------------------- |
| `id`         |  integer   | not null, primary key |
| `author_id`  |  integer   | not null, foreign key |
| `post_id`    |  integer   | not null, foreign key |
| `comment`    |    text    | not null              |
| `created_at` |  datetime  | not null              |
| `updated_at` |  datetime  | not null              |

* index on `author_id, unique: false`
* index on `post_id, unique: false`


