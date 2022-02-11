## This web app uses the following API routes to dynamically update the page for a single-page-app-like feel for specific features.
***
### /USERS

#### `PUT /users/:id` - A logged in user can update their user account.

#### `DELETE /users/:id` - A logged in user can change their active status to false on their account.
***
### /POSTS - (??? SHOULD ALL OF THESE ACTUALLY JUST BE FRONTEND ROUTES ???)

#### `PUT /api/posts/:id` - A logged in user can update their post.

#### `DELETE /api/posts/:id` - A logged in user can delete their post.
***
### /COMMENTS

#### `PUT /api/comments` - A logged in user can create a comment.

#### `PUT /api/comments/:id` - A logged in user can update their comments.

#### `DELETE /api/comments/:id` - A logged in user can delete their comment.