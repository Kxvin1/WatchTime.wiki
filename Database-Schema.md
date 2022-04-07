# Database Schema

![](https://i.imgur.com/K2uF0RX.png)

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string        | unique, not null |
| email         | string        | unique, not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |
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
| releaseDate   | datetime      | not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |
* `genreId` references `genres` table

## `reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       |  PK, not null |
| userId        | integer       |  foreign key, not null |
| movieId       | integer       |  foreign key, not null |
| rating        | numeric(2,1)  |  not null  |
| review        | text          |            |
| created_at    | datetime      |  not null |
| updated-at    | datetime      |  not null |
* `userId` references `users` table
* `movieId` references `movies` table

## `genres table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| genre         | string        | unique, not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |
* genre, `unique: true`

## `watchList table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key, not null |
| movieId       | integer       | foreign key, not null |
| watchStatusId | integer       | foreign key, not null |
* `userId` references `users` table
* `movieId` references `movies` table
* `watchStatusId`  references `watchStatus` table

## `watchStatus table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key, not null |
| name          | string        | not null |
* `userId` references `users` table