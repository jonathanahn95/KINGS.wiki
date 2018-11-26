## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null                  |
| `email`           | string    | not null, unique          |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has many `products`
+ has one `shopping cart`

## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id `           | integer   | not null                       |
| `category_id `       | integer   | not null                       |
| `name`               | text      | not null                       |
| `description`        | text      | not null                       |
| `price `             | float     | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `id`, `user_id`, `category_id`, `name`
+ belongs to `user`
+ has many `reviews`

## `review`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `business_id`     | integer   | not null, indexed, foreign key |             
| `rating`          | integer   | not null                       |             
| `body`            | text      | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `business_id` references `business`
+ index on `[:business_id, :user_id]`
+ index on `:user_id`
+ belongs to `user`
+ belongs to `business`

## `cart items`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null                       |    
| `product_id`      | integer   | not null                       |           
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `:category`
+ has many `businesses`



## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |



## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `author_id`       | integer   |                                |
| `product_id`      | integer   |                                |
| `rating`          | float     | not null                       |
| `body`            | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
