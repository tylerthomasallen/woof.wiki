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
* has_many liked_reviews

## `addresses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`street-address  `  | string    | not null, indexed, unique
`zip-code`        | string    | not null, indexed
`city`            | string    | not null, indexed
`business_id`     | integer   | not null, indexed

* belongs_to business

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
`rating `         | float     | not null, constraint [1-5]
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
`zip-code`        | string    | not null431

* has_many reviews

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`useful `         | boolean   | not null, default false
`funny      `     | boolean   | not null, default false
`cool      `      | boolean   | not null, default false
`user_id`         | integer   | not null, indexed
`review_id`      | integer   | not null, indexed

* belongs_to user
* belongs_to review
