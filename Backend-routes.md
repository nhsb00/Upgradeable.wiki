# HTML
* `GET/` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information of projects and comments
* `POST /api/users` - sign up
### `Session`
* `POST /api/session` - log in
* `DELETE /api/session` -log out
### `Projects`
* `GET /api/projects` - return all the projects
* `GET /api/projects/:id` - return an individual project
* `POST /api/projects` - create a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - delete a project
### `Steps`
* `GET /api/steps` - return all steps for a specific project
* `POST /api/projects/:id/steps` - create a step
* `PATCH /api/projects/:id/steps/:id` - edit a step
* `DELETE /api/projects/:id/steps/:id` - delete a step
### `Comments`
* `GET /api/comments` - return all comments for a specific project
* `POST /api/projects/:id/comments` - create a comment
* `PATCH /api/projects/:id/comments/:id` - edit a comment
* `DELETE /api/projects/:id/comments/:id` - delete a comment