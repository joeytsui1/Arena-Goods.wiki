# `user`

| Column Name     | Datatype |          Details          |
|-----------------|----------|:-------------------------:|
| `id`              | bigint   | not null, primary key     |
| `email`        | string   | not null, unique, indexed |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, unique, indexed        |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* `has_one cart`
* `has_one favorite_list`
* `has_many products`


# `product`

| Column Name | Datatype |        Details        |
|-------------|----------|:---------------------:|
| `id`          | bigint   | not null, primary key |
| `name`        | string   | not null              |
| `description` | string   | not null              |
| `size`        | integer  | not null              |
| `brand`       | string   | not null              |
| `quantity`    | integer  | not null              |
| `price`      | float    | not null              |
| `image_url`   | string   | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

* `has_many shopping_cart`
* `has_many favorite_list`

# `shopping_cart`

| Column Name | Datatype |        Details        |
|-------------|----------|:---------------------:|
| `id`          | bigint   | not null, primary key |
| `user_id`     | bigint   | not null, foreign key |
| `product_id`  | bigint   | not null, foreign key |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

* `belongs to user`
* `has_many product`

# `favorite_list`

| Column Name | Datatype |        Details        |
|-------------|----------|:---------------------:|
| `id`          | bigint   | not null, primary key |
| `user_id`    | bigint   | not null, foreign key |
| `product_id`  | bigint   | not null, foreign key |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

* `belongs to user`
* `has_many product`