## HTML

*  `GET /` `StaticPagesController#root` **(Unclear on what this is)**

## API Endpoints

### `users`
 *   `GET /api/users` - returns user information, including email, backed projects, created projects.
*    `POST /api/users` - Sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - return all projects
* `GET /api/projects/:id` - returns project
* `POST /api/project` - create a project
* `PATCH /api/project/:id` - edit a project
* `DELETE /api/project/:id` - remove a project

### `comments`
* `POST /api/projects/:project_id/comment` - comment on a project
* `DELETE /api/projects/:project_id/comment` - id