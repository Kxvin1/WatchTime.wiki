# Database Schema

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string        | unique, not null |
| email         | string        | unique, not null, indexed? |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |


## `movies table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| title         | string        |   not null |
| genreId       | integer       | foreign key (genre Id) |
| synopsis      | text          | not null      |
| runtime       | integer       | not null |
| releaseDate   | datetime      | not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |
* genreId references genres table

## `reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       |  PK, not null |
| userId        | integer       |  foreign key, not null |
| movieId       | integer       |  foreign key, not null |
| rating        | numeric(2,1)  |  not null  |
| review        | text          |       |
| created_at    | datetime      |  not null |
| updated-at    | datetime      |  not null |
* userId references users table
* movieId references movies table

## `genres table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| genre         | string        | unique, not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |

## `movie_genre_join table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| movieId       | integer       | foreign key, not null|
| genreId       | integer       | foreign key, not null|
* movieId references movies table
* genreId references genres table