# /login
## Log-in page
This page displays a log in form
* GET /login
* POST /login

# /signup
## Log-in page
This page displays a log in form
* GET /signup
* POST /signup

# /
This page displays the top ten rated shows in the database. Users who are not logged in can view the login or sign up links. Logged in users can see a list of currently reading.
* GET /
* POST /shows/:id/rating
* DELETE /shows/:id/rating

# /my-show-list
This page displays a list of all a logged in users currently watching, have watched, and want to watch, as well as the ability to edit or delete a status.
* GET /my-show-list

# /show/:id
This page displays the unique show with all of its data for users not signed up. Logged in users have the ability to view and change watch status through here.
* GET /show/:id
* POST /shows/:id/rating 
* DELETE /shows/:id/rating
* POST /shows/:id/rating
* DELETE /shows/:id/rating

