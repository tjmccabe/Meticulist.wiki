# Database Schema
## `users`

| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `boards`
| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `admin_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `description` | text | |
| `bgp_big_url` | text | |
| `bgp_small_url` | text | |
| `bgp_alt_text` | text | |
| `list_order` | text | not null, default: "[]" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `admin_id` references `users`
* index on `admin_id`

## `lists`
| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `board_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `card_order` | text | not null, default: "[]" |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `board_id` references `boards`
* index on `board_id`


## `cards`
| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `list_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `description` | text | |
| `due_date` | datetime | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `list_id` references `lists`
* index on `list_id`


## `comments`
| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `card_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `card_id` references `cards`
* index on `author_id`
* index on `card_id`

## `board_memberships`
| **Column Name** | **Data Type** | **Details** |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `board_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `board_id` references `boards`
* `user_id` references `users`
* index on `board_id`
* index on `user_id`