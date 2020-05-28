## Postgres Database Schema

### `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`        | string    | not null |
| `last_name`        | string    | not null |
| `birthday`       |date       | not null
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed,unique  |
| `network_id`.     | integer   | not null, indexed, foreign, unique|
| `created_at`     | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

### `conversations`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `body`             | string   | not null, primary key |
| `author_id`        | integer   | not null, foreign key |
| `parent_convo_id` | integer   | foreign key           |
| `group_id`        | integer   | foreign key           |
| `created_at`     | string    | not null              |
| `updated_at`     | string    | not null              |


### `groups`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string.   | not null               |  
| `About`       | string.   | not null                       |  
| `admin_id`   | integer.  | not null, indexed, foreign key| 
| `network_id`.     | integer   | not null, indexed, foreign, unique|
| `created_at` | string    | not null              |
| `updated_at` | string    | not null              |

### `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |  
| `user_id`    | integer    | not null, indexed, foreign key |
| `conversation_id`    | integer   | not null, indexed, foreign key |
| `created_at` | string    | not null                       |
| `updated_at` | string    | not null                       |

### `users_groups` 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `user`       | has_many  | not null, indexed              |
| `groups`     | has_many  | not null, indexed              |
| `created_at` | string    | not null                       |
| `updated_at` | string    | not null                       |