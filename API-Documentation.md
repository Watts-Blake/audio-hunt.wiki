## This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
***
### POST /users
An anonymous user can create an account.

### UPDATE /users/:id
A logged in user can update their user account.

### DELETE /users/:id
A logged in user can change their active status to false on their account.

### POST /api/posts
A logged in user can create a song post.

### POST /api/comments
A Logged in user can create a comment.

### PUT /api/posts/:id
A logged in user can update their post.

### PUT /api/comments/:id
A logged in user can update their comments.

### DELETE /api/posts/:id
A logged in user can delete their post.

### DELETE /api/comments/:id
A logged in user can delete their comment.