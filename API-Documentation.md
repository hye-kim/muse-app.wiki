### `Users`
- `GET` `api/users/` - returns all users
- `POST` `api/users` - creates a new user
- `GET` `api/users/:id` - returns specific user's information
- `PUT` `api/users/:id` - edits a specific user's information

### `Session`
- `POST` `api/session` - logs in a user
- `DELETE` `api/session` - logs out a user

### `Poems`
- `GET` `api/poems` - returns all poems
- `POST` `api/poems` - creates a new poem
- `GET` `api/poems/:id` - returns a specific poem's information
- `PUT` `api/poems/:id` - edits a specific poem
- `DELETE` `api/poems/:id` - deletes a specific poem

### `Annotations`
- `GET` `api/annotations` - returns all the annotations on a specific poem
- `POST` `api/annotations` - creates a new annotation on a specific poem
- `PUT` `api/annotations/:id` - edits an annotation on a specific poem
- `DELETE` `api/annotations/:id` - deletes an annotation on a specific poem

### `Comments`
- `GET` `api/comments` - returns all the comments on a specific poem
- `POST` `api/comments/` - creates a new comment on a specific poem
- `PUT` `api/comments/:id` - edits a comment on a specific poem
- `DELETE` `api/comments/:id` - deletes a comment on a specific poem

### `Votes`
- `GET` `api/annotations/:id/votes` - returns all the votes on a specific annotation
- `GET` `api/comments/:id/votes` - - returns all the votes on a specific comment
- `POST` `api/annotations/:id/votes` - creates a new vote on a specific annotation
- `POST` `api/comments/:id/votes` - creates a new vote on a specific comment
- `PUT` `api/annotations/:id/votes` - edits a vote on a specific comment
- `PUT` `api/comments/:id/votes` - edits a vote on a specific comment
