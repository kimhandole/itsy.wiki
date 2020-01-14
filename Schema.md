# Database Schema
### `users`
| column name       | data type | details                   |
| ----------------- |:---------:| ------------------------- |
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* associations: `has_many :products`, `has_many :reviews`, `has_one :cart`, `has_many :products` through `:cart`

### `shops`
| column name       | data type | details                          |
| ----------------- |:---------:| -------------------------------- |
| `id`              | integer   | not null, primary key            |
| `title`           | string    | not null, indexed                |
| `owner_id`        | integer   | not null, indexed, foreign_key       |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* `owner_id` references `users`
* `index` on `owner_id`
* associations: `has_many :products`, `belongs_to :user`

### `products`
| column name       | data type | details                          |
| ----------------- |:---------:| -------------------------------- |
| `id`              | integer   | not null, primary key            |
| `title`           | string    | not null, indexed                |
| `description`     | text      | not null, indexed                |
| `price`           | decimal   | not null, precision: 15, scale:2 |
| `shop_id`         | integer   | not null, indexed, foreign_key   |
| `cart_id`         | integer   | null, indexed, foreign_key       |
| `picture_url`     | string    | null                             |
| `category_id`     | integer   | not null, indexed                |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* `shop_id` references `shop`
* `cart_id` references `cart`
    * can be null if it is not in any cart
* `review_id` references `reviews`
* `category_id` references `categories`
* index on `title`
* index on `description`
* index on `shop_id`
* index on `cart_id`
* index on `review_id`
* index on `category_id`
* precision and scale on `price`
    * precision limits total number of digits to 15 (including decimals)
    * scale limits total number of decimals to 2
    * Maximum price for product is $9,999,999,999,999.99
* associations: `belongs_to :shop`, `has_many :reviews`, `has_many :categories`, `belongs_to :cart`, `has_many :consumers through :cart`

### `reviews`
| column name       | data type | details                          |
| ----------------- |:---------:| -------------------------------- |
| `id`              | integer   | not null, primary key            |
| `title`           | string    | not null                         |
| `body`            | text      | not null                         |
| `rating`          | decimal   | not null, precision: 2, scale:1  |
| `author_id`       | integer   | not null, indexed, foreign_key   |
| `product_id`      | integer   | not null, indexed, foreign_key   |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* `author_id` references `users`
* `product_id` references `products`
* index on [:author_id, :product_id]
* precision and scale on rating
    * precision limits total number of digits to 2 (including decimals)
    * scale limits total number of decimals to 1
    * Maximum rating for a product is 5.0
        * Maximum numerically is done on the model validations level
* associations: `belongs_to :author`, `belongs_to :product`

### `carts`
| column name       | data type | details                          |
| ----------------- |:---------:| -------------------------------- |
| `id`              | integer   | not null, primary key            |
| `customer_id`     | integer   | not null, indexed, foreign_key   |
| `product_id`      | integer   | not null, indexed, foreign_key   |
| `created_at`      | datetime  | not null                         |
| `updated_at`      | datetime  | not null                         |
* `customer_id` references `users`
* index on `customer_id`
* index on `product_id`
* associations: `belongs_to :product`, `belongs_to :customer`

### `categories`
| column name       | data type | details                   |
| ----------------- |:---------:| ------------------------- |
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `name`
* associations: `belongs_to :product`
