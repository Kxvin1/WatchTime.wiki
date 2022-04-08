# Database Schema

![](https://i.imgur.com/u2deGYy.png)


## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(25)        | unique, not null |
| email         | string(50)        | unique, not null |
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

``` diff
## Relationships

* User Table
@@ One to Many: user hasMany review
# One to Many: user hasMany shelf

* Movie Table
! Many to Many: movie hasMany shelf
+ One to Many: movie belongsTo genre

### Review Table
  - Many to One: review belongsTo movie
@@ Many to One: review belongsTo user

### Shelf Table
! Many to Many: shelf hasMany movie
# Many to One: shelf belongsTo user

### Genre Table
+ Many to One: genre hasMany movie

```
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
