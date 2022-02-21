## This web app uses the following API routes to dynamically update the page for a single-page-app-like feel for specific features.
***
### /USERS

#### `PUT /api/users/:id` - A logged in user can update their user account.

#### `DELETE /api/users/:id` - A logged in user can change their active status to false on their account.
***

#### `DELETE /api/posts/:id` - A logged in user can delete their post.
***
### /COMMENTS

#### `POST /api/comments` - A logged in user can create a comment.
***

#### `PUT /api/comments/:id` - A logged in user can update their comments.
***

#### `DELETE /api/comments/:id` - A logged in user can delete their comment.
***

### /SEARCH

#### `GET /api/search/:songName` - An anonymous user can search through posts
