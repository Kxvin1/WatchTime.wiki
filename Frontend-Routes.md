# User-facing routes

## `/login`

## Log In Page

This page displays a log in form

- `GET /login`
- `POST /login`


***


## `/signup`

## Sign In Page

This page displays a signup form

- `GET /signup`
- `POST /signup`

***

## `/`

## Home Page

This page displays the ten most recent movies, the most popular movies, as well as a navigation bar with login/signup or logout buttons, and links to the developers' GitHubs in the footer. 

- `GET /`
- `POST /`

***

## `/movies`

## Movies Page (All Movies)

This page displays an image gallery of all of the movies in the database. (add more if needed)

- `GET /movies`

***

## `/movies/:movieId`

## Movies Page (Specific Movie)

This page displays information about a specific movie. (add more if needed)

- `GET /movies/:movieId`


***

## `/watchlist`

## Watchlist Page

If logged in, this page displays the logged in user's current list of all movies in their list, as well as details such as watch status, rating, review, etc. (add more if needed)

- `GET /watchlist`
- `POST /watchlist`
- `PUT/PATCH /watchlist`
- `DELETE /watchlist/:movieId/delete` (?)

***

## `/movies/:movieId/reviews` (?)

## Review Page for Specific Movie

Tbd (add stuff)

- `GET /movies/:movieId/reviews`
- `POST /movies/:movieId/reviews`
- `PUT/PATCH /movies/:movieId/reviews`
- `DELETE /movies/:movieId/reviews/:reviewId`

