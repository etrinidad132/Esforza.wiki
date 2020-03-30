# Database Schema for Esforza (Stava Clone)

## `users`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `username` | string | not null, indexed, uniqueness: true | 
| `fname` | string | not null |
| `lname` | string | not null |
| `gender` | string | not null, includes (M, F, Other) |
| `session_token` | string | not null, indexed, uniqueness: true |
| `password_digest` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | string | not null |

## `routes`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed, uniqueness: true |
| `description` | text |  |
| `distance` | float | not null |
| `time` | integer | not null |
| `elevation` | integer | not null |
| `type` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | string | not null |

## `workouts`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed, uniqueness: true |
| `description` | text |  |
| `distance` | float | not null |
| `time` | integer | not null |
| `elevation` | integer | not null |
| `type` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | string | not null |
