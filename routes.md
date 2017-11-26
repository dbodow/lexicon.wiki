# Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### Users
* `POST /api/users` - sign up

### Session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Words
* `GET /api/words` - return relevant words (filtered by `data`/`params`)
* `GET /api/words/:word` - return word data matching a given word
* `PATCH /api/words/:word` - update a word (will only permit update of mastery level; bonus feature)

### Lists
* `GET /api/lists` - return list (filtered by `data`/`params`; mostly just the user's lists)
* `GET /api/lists/:id` - return a given list
* `POST /api/lists` - create a list
* `PATCH /api/lists` - update a list
* `DELETE /api/lists` - remove a list

### Quizzes
* `GET /api/quiz` - generate a new quiz

## Frontend Routes
* `/#/login`
* `/#/signup`
* `/#/quiz` - study a quiz and see results afterwards
* `/#/lookup` - search for a word in the dictionary
* `/#/lookup/:word` - view information about a given word
* `/#/lists` - see all of your current lists
* `/#/lists/:list_id` - view details (e.g. words / word progess) on a given list
* `/#/lists/new` - form to create a new list
* `/#/lists/new/confirm` - select words to actually include on the list & confirm creation.
