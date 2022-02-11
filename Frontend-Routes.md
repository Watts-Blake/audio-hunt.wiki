# User-Facing Routes
<!-- maybe using modal (not need?)
# /login
**Log in page**  This page displays a log in form
- GET /login
- POST /login -->
***
## /signup
**Sign up page**
This page displays a signup form.
- `GET /signup` - **Gets the sign-up form/sign-up page** 
- `POST /users` - **Create the new user (redirects to GET "/")**
***
## /
**Homepage**
This page displays homepage that displays the top 20 songs/posts (or latest songs/posts)
<!-- is / our homepage routes?? or /posts ? -->
- `GET /` - **Get the home page**
- `GET /posts` - **(redirects to GET "/")**
***
## /posts/:id
**Song Posts**
This page displays a particular song post and all of the comments on that post. 
`Users can make, edit, and delete their own comments, and read comments from all users.`

- `GET /posts/:id` - **Get a song post** 
- `GET /posts/add` - **Get a form to create a song post**
- `POST /posts/` - **Post a song post** 
- `GET /posts/:id/edit` - **Get the edit page for a song post** 
- `POST /posts/:id` - **Update a song post** 
- `GET /posts/:id/delete` - **Get the delete page for a song post** 
- `POST /posts/:id/delete` - **Delete a song post** 
***
## /users/:id
- `GET /users/:id` - **Get a user's profile page** 
- `GET /users/:id/edit` - **Get the edit page to the user's profile page**
<!-- - POST /users/:id API ROUTE -->
<!-- DELETE API ROUTE -->










