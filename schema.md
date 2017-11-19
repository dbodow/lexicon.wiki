# Database Schema

## Users
`users`

| column name | data type | details | 
|-------------|:-----------:|---------| 
| `id` | integer | not null, primary key | 
| `username` | string | not null, indexed, unique | 
| `password_digest` | string | not null | 
| `session_token` | string | not null | 
| `points` | integer | not null | 
| `created_at` | datetime | not null | 
| `updated_at` | datetime | not null | 

## Words

Words will be queried from two api calls to a [data source](http://www.developer.wordnik.com/docs.html): one call for a top example, and another call for a list of appropriate definitions. After a word has been queried once, it will be cached in the database; during word lookup and list creation, Lexicon will first search the database for an appropriate word, and if one is not found, initiate an api request to the data source. The source material will be stored to allow for proper attribution. This way, external api request volume will be minimized, peaking only for new list creation.

Since words can have one top_example from the data source, but many definitions, words will be stored with an example, in one table, and will associate to a separate definitions table.

`words`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `word` | string | not null, indexed, unique |
| `top_example` | string | not null |
| `example_source` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`definitions`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `word_id` | integer | not null, indexed |
| `pos` | string | not null |
| `definition` | string | not null |
| `attribution` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Lists
`lists`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | |
| `active` | boolean | default: true |

## Joins Tables

`listwords`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `list_id` | integer | not null, indexed |
| `word_id` | integer | not null, indexed |

`userlists`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `list_id` | integer | not null, indexed |
| `user_id` | integer | not null, indexed |