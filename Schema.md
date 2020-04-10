### Users
| Column name  | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `usename` | integer | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest ` | string | not null |
| `session_token ` | string | not null, indexed, unique |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* A `User` has many `Polls`

### Polls
| Column name | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* A `Poll` belongs to a `User`
* A `Poll` has many `Options` 

### Options
| Column name | Data type | Description |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `poll_id` | integer | not null, indexed, foreign key |
| `count` | integer | not null |
| `created_at ` | string | not null |
| `updated_at ` | string | not null |
* An `Option` belongs to a `Poll`
