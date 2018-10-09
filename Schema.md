## `businesses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed
`phone_number`    | string    | not null, indexed, unique
`website`         | string    | not null, indexed, unique
`more_business_info`| jsonb    | not null

* has_one address as addressable
* has_many categories
* has_many reviews
* has_many liked_reviews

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

* belongs_to addressable, polymorhpic: true


## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`business_id`     | integer   | not null, indexed, foreign key 

* belongs_to business

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating `         | float     | not null, constraint [1-5]
`body   `         | text      | not null
`business_id`     | integer   | not null, indexed, foreign key
`user_id`         | integer   | not null, indexed, foreign key

* belongs_to business
* belongs_to user
* has_many likes

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`first_name  `    | string    | not null
`last_name `      | string    | not null
`email`           | string    | not null, indexed
`password_digest` | integer   | not null, indexed
`session_token`   | integer   | not null, indexed

* has_many reviews
* has_one address as addressable

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`useful `         | boolean   | not null, default false
`funny      `     | boolean   | not null, default false
`cool      `      | boolean   | not null, default false
`user_id`         | integer   | not null, indexed, foreign key
`review_id`      | integer   | not null, indexed, foreign key

* belongs_to user
* belongs_to review
