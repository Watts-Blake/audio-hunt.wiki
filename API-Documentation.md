## This web app uses the following API routes to dynamically update the page for a single-page-app-like feel for specific features.
***
### /USERS

#### POST /users
An anonymous user can create an account.

#### POST /users/:id
A logged in user can update their user account.

#### DELETE /users/:id
A logged in user can change their active status to false on their account.
***
### /POSTS

#### POST /api/posts
A logged in user can create a song post.

#### PUT /api/posts/:id
A logged in user can update their post.

#### DELETE /api/posts/:id
A logged in user can delete their post.
***
### /COMMENTS

#### POST /api/comments
A Logged in user can create a comment.

#### PUT /api/comments/:id
A logged in user can update their comments.

#### DELETE /api/comments/:id
A logged in user can delete their comment.