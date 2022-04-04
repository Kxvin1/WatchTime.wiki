# WatchTime

**WatchTime**, a website where users can view movies as well as reviews, and keep lists about what they want to watch.

## 1. New account creation, log in, log out, and demo login
* Users can sign up, log in, and log out. // each person has their own user account
* Users can use a demo log in to try the site.
* Logged-in users can set their favorite movie and genre on their account page.
* Logged-in users can leave reviews on movie pages.
* Logged-in users are directed to their user page.
* Upon logging out, users are redirected to the home page.
* Unauthorized users cannot leave reviews, access watch lists, or access watch status.

## 2. Hosting on Heroku

## 3. User Account Page
- Their personal Watch Lists
  - Have Watched
  - Watching
  - Plan to Watch
* Allow users to set and display a personal bio.
* Display some number of recent reviews made.
* Display a navbar containing links to log out

## 4. Movie Page
- Movie Information
  - Movie Title
  - Movie Picture
  - Movie Rating (Star value and number of votes)
  - Movie Genres
  - User's Watch Status (displayed if logged in, hidden otherwise)
  - Movie Synopsis
  - Movie Basic Info (Length, Release Date, etc.)
  - Movie Reviews

## 5. Landing Page
* Navbar (log in, sign up)
* Display Top Movies
* Display Recent Movies
* Footer links to developer's githubs

## 6. Production ReadMe
* Brief explanation of what the app is and does.
* How to start development environment.
* Technologies used.
* Link to live site.
* Link to Wiki docs.
* Discussion of two features that show off the team's technical abilities.
* Discussion of both challenges faced and the way the team solved them.
* Code snippets to highlight the best code.

## 7. Bonus Features
* Links on movie pages to the trailer
* Search feature
* Tags // each person can receive recommendations based on movies they have watched
* Display total watch time and avg rating on profile page
* Can order listed movies based off different criteria: reviews



## Technologies Used
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Pug](https://img.shields.io/badge/Pug-FFF?style=for-the-badge&logo=pug&logoColor=A86454)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=Sequelize&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)


Books = Movies
Bookshelves = user's personal watch list or want to watch list (on the user's page)
Reviews = individual reviews on movies
Read Status = ability to place movies under the different bookshelf categories (on the movie's page)