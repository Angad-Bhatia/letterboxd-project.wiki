# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm in the signup modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in modal.
  * When I'm in the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm in either the sign up or login modal:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the home page.
      * So that I can easily log out to keep my information secure.

## Movies

### Create Movies
** As a logged in user, I want to be able to create new Movie Details.
  * When I'm on the `/new-movie` page:
    * I can create and submit a new Movie's artwork, and it's details.
      * So that I can share a movie I've seen and discover other people's opinions on it.

### Viewing Movies

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Movies.
  * When I'm on the `/movies` page:
    * I can view a list of all the movies on the site.
      * So that I can discover and watch new movies.

* As a logged in _or_ logged out user, I want to be able to view a specific movie's information.
  * When I'm on the `/movies/:id` page:
    * I can view the movie's information, as well as reviews of the movie.
      * So that I can discover new films, and see other people's thoughts on those films.


### Updating Movies

* As a logged in user, I want to be able to edit movie details I've added by clicking an Edit button associate with the Movie on my profile page.
  * When I'm on the `/users/:id/profile` pages:
    * I can click "Edit" to make permanent changes to the Movie Details I have added.
      * So that I can fix any errors I make in my Movie Details.

### Deleting Movies

* As a logged in user, I want to be able to delete movie details I've added by clicking a Delete button associate with the Movie on my profile page.
  * When I'm on the `/users/:id/profile` pages:
    * I can click "Delete" to permanently delete a Movie I have posted.
      * So that when I realize I have an error in my Movie, I can easily remove it.


## Reviews

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of random reviews.
  * When I'm on the `/reviews` page:
    * I can view random reviews.
      * So that I can discover people's thoughts about different movies.


### Create Reviews
** As a logged in user, I want to be able to create new reviews for posted films.
  * When I'm on the review modal:
    * I can create and submit a new review for a film.
      * So that I can share my thoughts on the film with the world.


### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review on the profile page.
  * When I'm on the `/users/:id/profile` page:
    * I can click "Edit" to make permanent changes to the reviews I have created.
      * So that I can update my opinion on a film.


### Deleting Reviews

* As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review on the user profile page.
  * When I'm on the `/users/:id/profile` page:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I have an error or if I no longer still have that opinion, I can remove my Review.


## Lists (Coming Soon)