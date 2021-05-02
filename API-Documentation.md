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
- `GET` `api/poems/:id` - returns a specific poem's information

### `Annotations`

- `GET` `api/annotations/:poemId` - returns all the annotations on a specific poem
- `POST` `api/annotations/` - creates a new annotation on a specific poem
- `PUT` `api/annotations/` - edits an annotation on a specific poem
- `DELETE` `api/annotations/` - deletes an annotation on a specific poem

### `Comments`

- `GET` `api/comments/:poemId` - returns all the comments on a specific poem
- `POST` `api/poems/:poemId/comments` - creates a new comment on a specific poem
- `PUT` `api/comments/:id` - edits a comment on a specific poem
- `DELETE` `api/comments/:commentId` - deletes a comment on a specific poem

### `Votes`

- `GET` `api/annotations/:annotationId/votes` - returns all the votes on a specific annotation
- `GET` `api/comments/:commentId/votes` - - returns all the votes on a specific comment
- `POST` `api/annotations/:id/votes` - creates/updates a new vote on a specific annotation
- `POST` `api/comments/:commentId/votes` - creates/updates a new vote on a specific comment
