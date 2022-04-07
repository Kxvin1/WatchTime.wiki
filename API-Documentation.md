# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Watch List
- A logged in user can create, read, update, or delete a movie in their watch list without causing a refresh/redirect.
  - `GET /watchLists/:userId`
  - `POST /watchLists/:userId`


## Reviews
- A logged in user can create, read, update, or delete a review they have created.
  - `GET /movies/:movieId`
  - `POST /movies/:movieId`
  - `PUT /movies/:movieId`

3 Options:
1) Full dynamic
2) Reviews on the movie page, but the form is a redirect