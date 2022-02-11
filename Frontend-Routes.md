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
For all users not logged in will be redirected to the signup page. Logged in users can view their currently watching, have watched, and want to watch. Logged in users have the ability to edit or delete a status.
* GET /my-show-list

# /show/:id
For all users, this page displays the unique show selected with all of its data. Logged in users have the ability to view and change watch status through here.
* GET /show/:id
* POST /show/:id/rating 
* DELETE /show/:id/rating
* POST /show/:id/rating
* DELETE /show/:id/rating

