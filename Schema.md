`users`
|  column name  | data type  | details                         |
|---------------|------------|---------------------------------|
|id             | integer    | not null, primary key           |
|username       | string     | not null, indexed, unique       |
|password_digest| string     | not null                        |
|session_token  | string     | not null, indexed, unique       |
* index on `username, unique: true`
* index on `session_token, unique: true`

`carts`
|  column name  | data type  | details                         |
|---------------|------------|---------------------------------|
|id             | integer    | not null, primary key           |
|contents       | array      | not null, default: []           |
|ordered        | boolean    | not null                        |
|author_id      | integer    | not null, indexed, unique       |
* index on `author_id, unique: true`
* foreign key on `author_id, unique: true`

