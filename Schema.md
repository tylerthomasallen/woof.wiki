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
`full-address  `  | string    | not null, indexed, unique
`zip-code`        | string    | not null, indexed
`city`            | string    | not null, indexed

## `categories`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`business_id`     | integer   | not null, indexed



