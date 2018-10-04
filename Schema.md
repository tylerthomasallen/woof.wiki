## `businesses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed
`phone-number`    | string    | not null, indexed, unique
`website`         | string    | not null, indexed, unique
`more-business-info`| jsonb    | not null

## `addresses`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`full-address  `  | string    | indexed, unique
`zip-code`        | string    | not null, indexed
`city`            | string    | indexed
`user_id`         | integer   | not null, indexed
`business_id`     | integer   | not null, indexed

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`business_id`     | integer   | not null, indexed

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating `         | float     | not null
`body   `         | text      | not null
`business_id`     | integer   | not null, indexed
`user_id`         | integer   | not null, indexed

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`first-name  `    | string    | not null
`last-name `      | string    | not null
`email`           | string    | not null, indexed
`password-digest` | integer   | not null, indexed
`friend_id`       | integer   | not null, indexed




