# Backend Routes
# HTML
* `GET / StaticPagesController#root`
# API Endpoints
# `users`
* `GET /api/users` - returns the user information of displayed pets and for the User Search feature
* `POST /api/users` - sign up
# `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
# `pets`
* `GET /api/pets` - returns relevant pets (filtered by data/params)
* `GET /api/pets/:id` - returns pet
* `POST /api/pet` - creates a pet
* `PATCH /api/pets/:id` - edit a pet
* `DELETE /api/pets/:id` - removes a pet


# `reviews`
* `POST /api/review` - creates a review
* `DELETE /api/review/:id` - delete a review


# `reviews`
* `POST /api/review` - creates a review
* `DELETE /api/review/:id` - delete a review
