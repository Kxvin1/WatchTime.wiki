# User-facing routes

## `/login`

## Log In Page

This page displays a log in form
- `GET /login`
- `POST /login`


## `/signup`

## Sign In Page

This page displays a signup form
- `GET /signup`
- `POST /signup`


## `/`

## Home Page

This page displays the ten most recent movies, the most popular movies, as well as a navigation bar with login/signup or logout buttons. 

- `GET /`
- `POST /`

## `/movies`

## Movies Page

This page displays an image gallery of all of the movies in the database

- `GET /movies`

## `/watchlist`

## Watchlist Page

If logged in, this page displays the logged in user's current list of all movies in their list, as well as details such as watch status, rating, review, etc. (tbd what will be here)

- `GET /watchlist`
- `POST /watchlist`
- `PUT/PATCH /watchlist`
- `DELETE /watchlist/:id`

## `/reviews` (?)

## Reviews Page

Tbd

- `GET /reviews`
- `POST /reviews`
- `PUT/PATCH /reviews`
- `DELETE /reviews/:id`

