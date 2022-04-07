# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Watch List
- A logged in user can create, read, update, or delete a movie in their watch list without causing a refresh/redirect.
  - `GET /watchLists/:userId`
  - `POST /watchLists/:userId`
  - `PUT/PATCH /watchLists/:userId/:watchListId`
  - `DELETE /watchLists/:userId/:watchListId`


## Reviews
- A logged in user can create, read, update, or delete a review they have created.
  - `GET /movies/:movieId/reviews`
  - `POST /reviews/:reviewId`
  - `PUT/PATCH /reviews/:reviewId`
  - `DELETE /reviews/:reviewId`

2 Options:
1) Full dynamic
2) Reviews on the movie page, but the form is a redirect