# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews
* A logged in user may delete one of their own reviews, removing it from the list of reviews without causing a refresh/redirect.
   * DELETE /show/review/:id/delete

## Watch Status
* A logged in user may change the watch status of a show by moving the show from one list to another, or add it to a list, on a show's page, without causing a refresh/redirect.
   * POST /shows/:id