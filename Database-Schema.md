# Database Schema

![](https://i.imgur.com/u2deGYy.png)

## Associations

``` diff

+ Users Table
  - One to Many: User hasMany Review
  - One to Many: User hasMany Shelf
  - Many to Many: User hasMany Movie

+ Movies Table
  - Many to Many: Movie hasMany Shelf
  - One to Many: Movie belongsTo Genre
  - Many to Many: Movie hasMany User

+ Reviews Table
  - Many to One: Review belongsTo Movie
  - Many to One: Review belongsTo User

+ Shelves Table
  - Many to Many: Shelf hasMany Movie
  - Many to One: Shelf belongsTo User

+ Genres Table
  - Many to One: Genre hasMany Movie

- WatchList Table
  - Join table for movies and shelves

```



## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(25)    | unique, not null |
| email         | string(50)    | unique, not null |
| hashedPassword| string.binary | unique, not null |
* username, `unique: true`
* email, `unique: true`


## `movies table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| title         | string        |   not null |
| genreId       | integer       | foreign key |
| synopsis      | text          | not null      |
| runtime       | integer       | not null |
| image         | string        | not null |
| releaseDate   | date          | not null |
* `genreId` references `genres` table

## `reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       |  PK, not null |
| userId        | integer       |  foreign key, not null |
| movieId       | integer       |  foreign key, not null |
| rating        | numeric(2,1)  |  not null  |
| review        | text(255)     |            |
* `userId` references `users` table
* `movieId` references `movies` table

## `genres table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| genre         | string        | unique, not null |
* genre, `unique: true`

## `watchList table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| shelfId       | integer       | foreign key, not null |
| movieId       | integer       | foreign key, not null |
* `shelfId` references `shelves` table
* `movieId` references `movies` table

## `shelves table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key, not null |
| watchStatus   | string        | unique, not null |
* `userId` references `users` table
* watchStatus, `unique: true`

