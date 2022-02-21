# /
## Home page
This is the home page. This page shows the top rated shows in the database.
* GET /

# /users
## Log-in page
This page displays a log in form, and sign in form.
* GET /users/login/demo
* GET /users/login
* POST /users/login
* GET /users/register
* POST /users/register
* POST /users/logout

# /my-show-list
** My Shows page
All users not logged in will be redirected to the signup page. Logged in users can view their "want to watch", "currently watching", and "watched" lists. Logged in users are also able to delete any show from their list.
* GET /my-show-list
* POST /my-show-list/:id/show/:id/delete

# /show
## Show's page
This page displays all the shows in the database. Users who are not logged in can view all the shows, the shows' details, as well as reviews left on the shows' pages by other users. Logged in users can write reviews for any show, edit and delete their reviews, as well as add shows to their lists from shows' pages.
* GET /show
* GET /show/:id
* POST /show/:id
* GET /show/:id/review
* POST /show/:id/review
* GET /show/review/:id/edit
* POST /show/review/:id/edit
* DELETE /show/review/:id/delete


