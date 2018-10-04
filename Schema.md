## `businesses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed
`phone-number`    | string    | not null, indexed, unique
`website`         | string    | not null, indexed, unique
`more-business-info`| jsonb    | not null

* has_one address
* has_many categories
* has_many reviews
* has_many liked_reviews through reviews
* has_many photos

## `addresses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`full-address  `  | string    | indexed, unique
`zip-code`        | string    | not null, indexed
`city`            | string    | indexed
`user_id`         | integer   | not null, indexed
`business_id`     | integer   | not null, indexed

* belongs_to business
* belongs_to user

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`business_id`     | integer   | not null, indexed

* belongs_to business

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating `         | float     | not null
`body   `         | text      | not null
`business_id`     | integer   | not null, indexed
`user_id`         | integer   | not null, indexed

* belongs_to business
* belongs_to user
* has_many likes

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`first-name  `    | string    | not null
`last-name `      | string    | not null
`email`           | string    | not null, indexed
`password-digest` | integer   | not null, indexed
`friend_id`       | integer   | not null, indexed

* belongs_to friend
* has_many friends
* has_many reviews
* has_one address
* has_many liked_reviews
* has_many photos

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`useful `         | integer   | not null, default 0
`funny      `     | integer   | not null, default 0
`cool      `      | integer   | not null, default 0
`user_id`         | integer   | not null, indexed
'review_id'       | integer   | not null, indexed

* belongs_to user
* belongs_to review

## `photos`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`url`             | string    | not null, indexed
`user_id`         | integer   | not null, indexed
`business_id`     | integer   | not null, indexed

* belongs_to user
* belongs_to business





