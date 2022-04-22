# HTML

* `GET /` `StaticPagesController`

# API Endpoints

## `users`

* `GET /api/users/:id` - info for specific user
* `POST /api/users` - sign up

## `session`

* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

## `auteur-flix`

* `GET /api/auteur-flix/:id` - returns an auteur-flix

## `profiles`

* `GET /api/users/:id/profiles` - returns all profiles for the user
* `GET /api/profiles/:id` - returns the profile
* `POST /api/users/:id/profiles` - creates a profile
* `PATCH /api/profiles/:id` - updates a profile
* `DELETE /api/profiles/:id` - deletes profile


## `my_auteur_list`

* `POST /api/my_auteur_list ` - adds an auteur_flix to the list
* `DELETE /api/my_auteur_list/:id` - removes an auteur-flix from the list 


