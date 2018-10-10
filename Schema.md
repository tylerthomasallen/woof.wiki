## `dogs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed, unique true
`hypoallergenic ` | boolean   | not null, default false
`sheds      `     | boolean   | not null, default false
`good_with_kids`  | boolean   | not null, default false
`address_line_one  `  | string    | not null, indexed, unique
`address_line_two  `  | string    | not null
`zip_code`        | string    | not null
`state`        | string    | not null
`city`            | string    | not null
`lat`            | string    | not null, indexed
`lng`            | string    | not null, indexed

* index on `name, unique: true`
* index on `address_line_one, unique: true`
* index on `lat`
* index on `lng`

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`dog_id`     | integer   | not null, indexed, foreign key
`type_id`     | integer   | not null, indexed, foreign key

* `dog_id` references `dogs`
* `type_id` references `types`
* index on `dog_id`
* index on `type_id`


## `types`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`category_id`     | integer   | not null, indexed, foreign key 

* `category_id` references `categories`
* index on `category_id`
* index on `name, unique: true`

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating `         | float     | not null
`body   `         | text      | 
`dog_id`     | integer   | not null, indexed, foreign key
`user_id`         | integer   | not null, indexed, foreign key

* dog_id belongs_to dog (dog table)
* user_id belongs_to user (user table)
* has_many likes (review_id from likes table)

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`first_name  `    | string    | not null
`last_name `      | string    | not null
`email`           | string    | not null, indexed, unique true
`password_digest` | string   | not null
`session_token`   | string   | not null, indexed, unique true

* has_many reviews (review_id from reviews table)
* has_one address as addressable (addressable_id from addressable table)

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`useful `         | boolean   | not null, default false
`funny      `     | boolean   | not null, default false
`cool      `      | boolean   | not null, default false
`user_id`         | integer   | not null, indexed, foreign key
`review_id`      | integer   | not null, indexed, foreign key

* user_id belongs_to user (users table)
* review_id belongs_to review (reviews table)

## `saves`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`dog_id `         | integer   | not null, indexed, foreign key 
`user_id     `    | integer   | not null, indexed, foreign key

* dog_id belongs_to dog (dogs table)
* user_id belongs_to user (users table)