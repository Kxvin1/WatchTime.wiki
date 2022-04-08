# User Stories

## Navigation Bar
- As an unauthorized user, I would like to have a Login and Register button.
  - So that I can easily log in or register to the site and start accessing the site's functionality.
- As a logged in user, I would like a button to easily take me to my user page (`/users/:id`).
- I would like a button to easily take me to the landing page (`/`).

## Users


### Sign Up

- As a new user, I want to be able to sign up via a sign up form.
  - When I am on the `/signup` page:
    - I would like to be able to enter an email, username, and password on the clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign up form.
      - I would like the website to redirect me to my watch lists upon sign up.
      - So that I can access the site's functionality.
  - When I enter invalid data on the sign up form:
    - I would like to be informed of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without having to refill forms I entered valid data into.

### Log In

- As a registered and unauthorized user, I want to be able to log into the website via a log in form.
  - When I am on the `/login` page
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log in form.
      - I would like the website to redirect me to my watch lists upon logging in.
      - So that I can seamlessly access the site's functionality.
  - When I enter invalid data on the log in form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I am on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent movie releases and most popular movies.
      - So that I can easily log out and keep my information secure.

## Watch Lists


### Create

- As a logged in user, I want to be able to add movies to one of the three available Watch Lists.
  - If I am on a specific movie's info page, I can click on a button and add that movie to my Watch Lists with the appropriate watch status.
  - I would like to be able to select my watch status by using a drop down with the available options.

### Read

- As a logged in user, I want to be able to view all the movies on each of the three available Watch Lists.
  - On the Watch List page, I would like to be able to click on the title of a movie and be redirected to the Info Page for that movie.

### Update

- As a logged in user, I want to be able to edit which movies are on each of the three available Watch Lists.
  - I would like for the changes to be made to the page without having to reload the page.
  - I would like to be able to change my watch status by clicking a drop down with the available options.

### Delete

- As a logged in user, I want to be able to remove which movies are on each of the three available Watch Lists.
  - I would like a confirmation and cancel button to appear to make sure that I want to delete the movie from my Watch List.
    - Upon successful deletion, I would like for the changes to be made to the page without having to reload the page.

## Reviews


### Create

- As a logged in user, I would like to be able to leave a review for the movie at the bottom of the page.
  - Upon successful completion of the review, I would like the review to appear at the top of the reviews without having to reload the page.
- When I enter invalid data on the review:
  - I would like the website to inform me of the validations I failed to pass.

### Read

- I would like to be able to view reviews left on movies at the bottom of the movie's information page.

### Update

- I would like to be able to edit a review I have left by clicking a button and filling out a form.
  - I would like the edit form to be prefilled with my previous review.
  - Upon successful completion of the edit form, I would like the review to appear at the top of the reviews without having to reload the page.
- When I enter invalid data on the review edit form:
  - I would like the website to inform me of the validations I failed to pass.

### Delete

- I would like to be able to delete a review I have left on the movie.
  - I would like a confirmation and cancel button to appear to make sure that I want to delete the review from the movie.
    - Upon successful deletion, I would like the page to reflect the change without having to reload the page.

## Movie Pages


### Display

- As a user, regardless of whether or not I am logged in, I would like to be able to view information about the movie
  - Information I would like displayed includes: Title, Picture, Synopsis, Average Rating, Genre, Reviews and Basic Info.

### User Interaction

- As a logged in user, I would also like to interact with the movie information page.
  - I would like to be able to give it a rating from 1 to 5 stars and that rating persist when I leave the page.
  - I would like to be able to set the movie to one of my Watch Lists and that choice persist when I leave the page.
  - I would like to be able to leave a review on the movie page.

## Landing Page


### Display

- As a user, regardless of log in status, I would like to be able to see a list of recent releases as well as a list of popular movies.
- As a logged in user, I would like for my three available Watch Lists to be displayed
  - So that I can easily navigate to their dedicated pages.

## Profile Page -- BONUS

- As a logged in user, I want to be able to access a profile page
  - This page should have a profile picture that I can edit.
  - This page should have an area for a bio that I can fill out.
  - This page should display all the movies on my watch lists.
    - I would also like to have a button to take me to my watch lists, so that I can edit them.
- When I enter invalid data on the profile form:
  - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
    - So that I can try again without needing to refill forms I entered valid data into.