# Database Schema

## `users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string        | unique, not null |
| email         | string        | unique, not null, indexed? |
| favoriteMovie | integer       | foreign key (movie Id)     |
| favoriteGenre | integer       | foreign key (genre Id)     |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |

## `movies table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| title         | string        |   not null |
| genre         | integer       | foreign key (genre Id) |
| synopsis      | text          | not null      |
| runtime       | integer       | not null |
| releaseDate   | datetime      | not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |

## `reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       |  PK, not null |
| userId        | integer       |  foreign key (User Id), not null |
| movieId       | integer       |  foreign key (Movie Id), not null |
| rating        | numeric(2,1)  |  not null  |
| review        | text          |       |
| created_at    | datetime      |  not null |
| updated-at    | datetime      |  not null |

## `genre table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| genre         | string        | unique, not null |
| created_at    | datetime      | not null |
| updated-at    | datetime      | not null |