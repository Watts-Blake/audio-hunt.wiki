# User-Facing Routes
<!-- ## /login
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

## /songs/:songId
**Song Posts** This page displays a song post and all of the comments on the post. 
-	Users can make, look at, edit, delete comments on the page `(Users can only edit, delete their own comments)`

- **Read a song post** GET /songs/:songId
- **Read a create song post page** GET /songs/add
- **Post a song post** POST /songs/
- **Read a edit song post page** GET /songs/:songId/edit
- **Update a song post** POST /songs/:songId
- **Read a delete song post page** GET /songs/:songId/delete
- **Delete a song post** POST /songs/:songId/delete


## /users/:id
- GET /users/:id
- GET /users/:id/edit
<!-- - POST /users/:id API ROUTE -->
<!-- DELETE API ROUTE -->



<!-- 
## /songs/:songId/comments
**Comments**
- 




This page displays the ten most recent FauxTweets and their FauxLikes, as well as a navigation bar with login/signup or logout buttons. Each FauxTweet has an update and delete button if it belongs to the currently logged in user. Logged in users can FauxLike the FauxTweets on this page.

# GET /
# POST /fauxtweets/:id/fauxlikes
# DELETE /fauxtweets/:id/fauxlikes
# /fauxtweets
This page displays a form with which a logged in user can craft a new FauxTweet, as well as a navigation bar with login/signup or logout buttons.

# POST /fauxtweets
# /fauxtweets/:id
This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the FauxTweet, this page also displays an update and delete button. Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments. The logged in owners of those FauxComments can update or delete them.

# GET /fauxtweets/:id
# POST /fauxtweets/:id/fauxlikes
# DELETE /fauxtweets/:id/fauxlikes
# POST /fauxtweets/:id/fauxcomments
# DELETE /fauxtweets/:id/fauxcomments -->

