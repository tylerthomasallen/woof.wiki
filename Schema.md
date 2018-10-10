## `dogs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed, unique true
`hypoallergenic ` | boolean   | not null, default false
`sheds      `     | boolean   | not null, default false
`good_with_kids`  | boolean   | not null, default false

* has_many categories (dog_id from types)
* has_many reviews (dog_id from reviews table)
* has_many saves (dog_id from saves table)

## `addresses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`address_line_one  `  | string    | not null, indexed, unique
`address_line_two  `  | string    | not null, indexed, unique
`zip_code`        | string    | not null, indexed
`state`        | string    | not null, indexed
`city`            | string    | not null, indexed
`addressable_id`  | integer  | not null, indexed, foreign key
`addressable_type` | string | not null, indexed

* addressable_id belongs_to addressable, polymorhpic: true (dog table, user table)

## `categorized_dogs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`dog_id`     | integer   | not null, indexed, foreign key
`type_id`     | integer   | not null, indexed, foreign key


## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`dog_id`     | integer   | not null, indexed, foreign key 

* dog_id belongs_to dog (dog table)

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