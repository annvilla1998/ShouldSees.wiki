# /
## Home page
This is the home page
* GET /

# /users
## Log-in page
This page displays a log in form, and sign in form
* GET /users/login/demo
* GET /users/login
* POST /users/login
* GET /users/register
* POST /users/register
* POST /users/logout

# /show
## Shows page
This page displays the top ten rated shows in the database. Users who are not logged in can view the login or sign up links. Logged in users can see a list of currently reading.
* POST /show/:id
* GET /show/:id/review
* POST /show/:id/review
* GET /show/review/:id/edit
* POST /show/review/:id/edit
* DELETE /show/review/:id/delete

# /my-show-list
All users not logged in will be redirected to the signup page. Logged in users can view their currently watching, have watched, and want to watch. Logged in users have the ability to edit their watch status and delete a show from their list.
* GET /my-show-list
* POST /my-show-list/:id/show/:id/delete

# /show/:id
All users will see the unique show selected with all of its data. Logged in users have the ability to view and change watch status through here.
* GET /show/:id
* POST /show/:id/review
* DELETE /show/:id/review

# /show
All users can view every show in the database
* GET /show

# /show/:genre
All users can view all shows with the unique genre, selected from the navigation dropdown.
* GET /show/:genre


