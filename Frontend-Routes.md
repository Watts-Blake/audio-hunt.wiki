# User-Facing Routes
<!-- maybe using modal (not need?)
# /login
**LOG IN PAGE** - This page displays a log in form
- GET /login
- POST /login -->
***
## /signup
**SIGN UP PAGE** - This page displays a signup form. The form will include the following fields: name, email, username (@first_last), age verification checkbox, an optional bio, and a continue button. 
- `GET /signup` - Gets the sign-up form/sign-up page
- `POST /users` - Create a new user (redirects to GET "/")
***

## /
**HOMEPAGE** - This page displays homepage that displays the top 20 songs/posts (or latest songs/posts)
- `GET /` - Get the home page
- `GET /posts` - (redirects to GET "/")
***

## /posts/:id
**SONG POSTS** - This page displays a particular song post and all of the comments on that post. Logged in users can make, edit, and delete their own comments, but all users can read comments from other users.
- `GET /posts/:id` - Get a song post
- `GET /posts/add` - Get a form to create a song post
- `POST /posts/` - Post a song post
- `GET /posts/:id/edit` - Get the edit page for a song post
- `POST /posts/:id` - Update a song post
- `GET /posts/:id/delete` - Get the delete page for a song post
- `POST /posts/:id/delete` - Delete a song post
***

## /users/:id
- `GET /users/:id` - Get a user's profile page
- `GET /users/:id/edit` - Get the edit page for the user's profile page

## /users/:id/comments
**USER COMMENTS PAGE** 
- `GET /users/:id/comments` - Get all of the user's comments on every song page



<!-- - POST /users/:id API ROUTE -->
<!-- DELETE API ROUTE -->










