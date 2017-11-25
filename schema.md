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

Words will be queried from two api calls to a [data source](http://www.developer.wordnik.com/docs.html): one call for examples, and another call for a list of appropriate definitions. After a word has been queried once, it will be cached in the database; during word lookup and list creation, Lexicon will first search the database for an appropriate word, and if one is not found, initiate an api request to the data source. The source name will be stored to allow for proper attribution. This way, external api request volume will be minimized, peaking only for new list creation. The wordnik api allows for 15,000 hourly api calls under its free plan.

Since words can have many definitions and examples, words, examples, and definitions will be stored in separate tables and associated.

`words`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `word` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`definitions`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `pos` | string | not null |
| `definition` | string | not null, unique |
| `attribution` | string |  |
| `word_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`examples`

| column name | data type | details |
|---|:---:|---|
| `id` | integer | not null, primary key |
| `example` | string | not null, unique |
| `example_source` | string |  |
| `word_id` | integer | not null, indexed |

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