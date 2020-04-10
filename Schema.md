# Database Schema for Esforza (Stava Clone)

## `users`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `username` | string | not null, indexed, uniqueness: true |  
| `fname` | string |  |
| `lname` | string |  |
| `birthday` | string |  |
| `gender` | string | includes (M, F, Other) |
| `location` | integer | (zipcode) |
| `session_token` | string | not null, indexed, uniqueness: true |
| `password_digest` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `routes`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed |
| `description` | text |  |
| `distance` | float | not null |
| `time` | integer | not null |
| `elevation` | integer | not null |
| `activity_type` | string | not null, includes (ride, run) |
| `route_type` | string | not null, includes (road, MTB, cyclocross, road, trail) |
| `thumbnail` | text | not null (url to static map image) |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `:routes [:user_id, :name], unique: true`
* `coordinates` column has been removed and a `locations` table will created in it's place

## `workouts`
| Column Name | Data Type | Details |
| ----------- | ----------- | ------ |
| `id` | string | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `name` | string | not null, indexed, uniqueness: true |
| `date` | integer | not null |
| `description` | text |  |
| `distance` | float | not null |
| `time` | integer | not null |
| `elevation` | integer | not null |
| `activity_type` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |