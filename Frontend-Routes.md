# User-Facing Routes
<!-- maybe using modal (not need?)
# /login
**Log in page**  This page displays a log in form
- GET /login
- POST /login -->

## /signup
**Sign up page**
This page displays a signup form.
- GET /signup
- POST /users

## /
**Homepage**
This page displays homepage that displays the top 20 songs/posts (or latest songs/posts)
<!-- is / our homepage routes?? or /posts ? -->
- GET /
- GET /posts **(redirects to GET "/")**

## /posts/:id
**Song Posts**
This page displays a particular song post and all of the comments on that post. 
`Users can make, edit, and delete their own comments, and read comments from all users.`

- **Get a song post** GET /posts/:id
- **Get a form to create a song post** GET /posts/add
- **Post a song post** POST /posts/
- **Get the edit page for a song post** GET /posts/:id/edit
- **Update a song post** POST /posts/:id
- **Get the delete page for a song post** GET /posts/:id/delete
- **Delete a song post** POST /posts/:id/delete


## /users/:id
- GET /users/:id
- GET /users/:id/edit
<!-- - POST /users/:id API ROUTE -->
<!-- DELETE API ROUTE -->










