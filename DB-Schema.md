# **Database Schema**

## `users`
| Users       | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique          |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

|ref variable | Model     | back_populates        |
|-------------|-----------|-----------------------|
| movies      | Movie     | user                  |
| reviews     | Review    | user                  |
| lists       | List      | user                  |


## `movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| title       | string(60)| not null              |
| rating      | string(5) | not null              |
| art         | string    |                       |
| tagline     |string(100)| not null              |
| summary     | text      | not null              |
| year        | integer   | not null              |
| genre       | string(60)| not null              |
| director    | string(60)| not null              |
| writer      | string(60)| not null              |
| cast        | text      | not null              |
| trailer_url | string(60)|                       |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

|ref variable | Model     | back_populates        |
|-------------|-----------|-----------------------|
| user        | User      | movies                |
| reviews     | Review    | movie                 |
| lists       | List      | movies                |


## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
| like        | boolean   | not null              |
| stars       | integer   | not null              |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

| rship name  | Model     | back_populates        |
|-------------|-----------|-----------------------|
| user        | User      | reviews               |
| movie       | Movie     | reviews               |


## `lists`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        |string(200)| not null              |
| image       | string(60)| not null              |
| description | text      |                       |
| watchlist   | boolean   | not null              |
| favorites   | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

| rship name  | Model     | back_populates        |
|-------------|-----------|-----------------------|
| user        | User      | lists                 |
| movie       | Movie     | lists                 |


## `catalogs` (JOIN Table)
| column name | data type | details               |
|-------------|-----------|-----------------------|
| movie_id    | integer   | not null, foreign key |
| list_id     | integer   | not null, foreign key |


## `Follows (BONUS)` (Join Table)
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| following_user_id | integer   | not null, foreign key |
| followed_user_id  | integer   | not null, foreign key |

DB Diagram

<img width="1279" alt="letterboxd-db-diagram" src="https://github.com/Angad-Bhatia/letterboxd-project/assets/128391290/793ed897-1e5e-47ad-9804-97d10f13e74e">
