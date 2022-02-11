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
### This page displays the top ten rated shows in the database. We can also view the login or sign up links. For logged in users we can see a list of currently reading.
* GET /
* POST /shows/:id/rating
* DELETE /shows/:id/rating

# /my-show-list
### This page displays a list of all of our currently watching, have watched, and will watch as well as the ability to edit or delete.
* GET /my-show-list

# /show/:id
### This page displays the unique show with all of its data. Logged in users can also have the ability to change watch status through here.
* GET /show/:id
* POST /shows/:id/rating 
* DELETE /shows/:id/rating
* POST /shows/:id/rating
* DELETE /shows/:id/rating

