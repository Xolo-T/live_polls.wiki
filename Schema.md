### Users
| Column name | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `usename` | integer | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest ` | string | not null |
| `session_token ` | string | not null, indexed, unique |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* index on `username, unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

### Questions
| Column name | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `body` | string | not null |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* `author_id` references `users`
* index on `author_id`

### Answers
| Column name | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `question_id` | integer | not null, indexed, foreign key |
| `body` | string | not null |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* `user_id` references `users`
* `question_id` references `questions`
* index on `[:question_id, :user_id]`, unique: true