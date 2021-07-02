## Users

| column name     | date type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## CartItems

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A cart belongs to a user
* A cart has many products


## Items

| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| description        | string    | not null                |
| price       | integer   | not null, primary key          |
| category_id | integer    | not null, foreign key          |
| creator_id  | integer   | not null, foreign key                       |
| name        | string    | not null, unique               |
| category    | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* An item belongs to a user
* An item belongs to a category

## Reviews
| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| item_id     | integer   | not null, indexed, foreign key |
| Title       | string    | not null, indexed              |
| Body        | text      | not null, indexed              |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* A review belongs to an Item
* A review has many authors


## Photos
| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| url        | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Favorites
| column name | date type | details                        |
|-------------|-----------|--------------------------------|
| item_id     | integer   | not null, indexed, foreign key |
| user_id     | string    | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* Favorite belongs to a user
* Favorite belongs to an item
