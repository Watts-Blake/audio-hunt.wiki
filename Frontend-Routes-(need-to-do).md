# User-Facing Routes
<!-- maybe using modal (not need?)
# /login
**Log in page**  This page displays a log in form
- GET /login
- POST /login -->

## /signup
**Sign up page**  This page displays a signup form.
- GET /signup
- POST /users

## /
**Homepage** This page displays homepage that displays the top 20 songs/posts (or latest songs/posts)
<!-- is / our homepage routes?? or /posts ? -->
- GET /
- GET /posts **=> Redirect to /**

## /posts/:id
**Song Posts** This page displays a song post and all of the comments on the post. 
-	Users can make, look at, edit, delete comments on the page `(Users can only edit, delete their own comments)`

- **Read a song post** GET /posts/:id
- **Read a create song post page** GET /posts/add
- **Post a song post** POST /songs/
- **Read a edit song post page** GET /posts/:id/edit
- **Update a song post** POST /posts/:id
- **Read a delete song post page** GET /posts/:id/delete
- **Delete a song post** POST /posts/:id/delete


## /users/:id
- GET /users/:id
- GET /users/:id/edit
<!-- - POST /users/:id API ROUTE -->
<!-- DELETE API ROUTE -->










