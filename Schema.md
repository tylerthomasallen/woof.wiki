## `dogs`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `          | string    | not null, indexed, unique
`hypoallergenic ` | boolean   | not null, default false
`sheds      `     | boolean   | not null, default false
`good_with_kids`  | boolean   | not null, default false
`temperment`  | string  | not null
`address_line_one  `  | string    | not null, indexed, unique
`address_line_two  `  | string    | not null
`zip_code`        | string    | not null
`state`        | string    | not null
`city`            | string    | not null
`lat`            | float    | not null, indexed
`lng`            | float    | not null, indexed

* index on `name, unique: true`
* index on `address_line_one, unique: true`
* index on `lat`
* index on `lng`

## `dog_types`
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
`dog_type_id`     | integer   | not null, indexed, foreign key 

* `dog_type_id` references `dog_types`
* index on `dog_type_id`
* index on `name, unique: true`

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`rating `         | integer     | not null
`body   `         | text      | 
`dog_id`     | integer   | not null, indexed, foreign key
`user_id`         | integer   | not null, indexed, foreign key

* `dog_id` references `dogs`
* `user_id` references `users`
* index on `dog_id`
* index on `user_id`

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`first_name  `    | string    | not null
`last_name `      | string    | not null
`email`           | string    | not null, indexed, unique
`zipcode`           | string    | not null
`password_digest` | string   | not null
`session_token`   | string   | not null, indexed, unique

* index on `email, unique: true`
* index on `session_token, unique: true`