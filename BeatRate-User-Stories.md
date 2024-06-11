# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to enter my username, email, password, first name, last name, description, and image URL on a simple signup form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log In

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/landing` page:
    * I would like to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/landing` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/landing` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Musicians

### Sign Up

* As an unregistered and unauthorized musician, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/landing` page:
    * I would like to enter my musician/band name, email, password, description, genre, and image URL on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log In

* As a registered and unauthorized musician, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/landing` page:
    * I would like to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo Musician

* As an unregistered and unauthorized musician, I would like an easy to find and clear button on both the `/landing` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/landing` page:
    * I can click on a Demo Musician button to log me in and allow me access as a normal musician.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in musician, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Review

* As a logged-in user, I want to be able to post a review for an album.
  * When I'm on the `/albums/:id` page:
    * I can write and submit a new review.
      * So that I can share my opinions and experiences with other users.

### Edit Review

* As a logged-in user, I want to be able to edit my reviews.
  * When I'm on my profile page:
    * I can edit the content of my review.
      * So that I can update or correct my opinions.

### Delete Review

* As a logged-in user, I want to be able to delete my reviews.
  * When I'm on my profile page:
    * I can delete the review I have posted.
      * So that I can remove reviews I no longer want to share.

### View Reviews

* As a logged-in user, I want to be able to view all reviews for a musician's albums
  * When I'm on the musician profile page:
    * I can see all reviews posted by other users.
      * So that I can read and interact with others' opinions.

## Albums

### Create Album

* As a logged-in musician, I want to be able to add new albums.
  * When I'm on my profile page:
    * I can add the title, release date, description, and image url for a new album.
      * So that I can share my music with fans.

### Edit Album

* As a logged-in musician, I want to be able to edit my albums.
  * When I'm on my profile page:
    * I can update the title, release date, and description, and image url of an album.
      * So that I can keep my album information current.

### Delete Album

* As a logged-in musician, I want to be able to delete my albums.
  * When I'm on my profile page:
    * I can delete the album.
      * So that I can remove albums I no longer want to share.

### View Albums

* As a musician, I want to be able to view my albums.
  * When I'm on my profile page:
    * I can see a list of all the albums I have added.
      * So that I can manage my discography.

## Songs

### Create Song

* As a logged-in musician, I want to be able to add songs to albums.
  * When I'm on the edit album form page:
    * I can add the title and duration in seconds for a new song.
      * So that I can share individual tracks with my fans.

### Delete Song

* As a logged-in musician, I want to be able to delete songs from albums.
  * When I'm on the edit album form page:
    * I can delete the song.
      * So that I can remove songs I no longer want to share.

### View Songs

* As a logged-in user, I want to be able to view songs within an album.
  * When I'm on my profile page:
    * I can see a list of all songs in the album.
      * So that I can listen to individual tracks.

## User/Musician Bio

### Create Bio

* As a logged-in user/musician, I want to be able to create a bio.
  * When I'm on the `/profile/edit` page:
    * I can add information about myself.
      * So that I can share my background and interests with others.

### Edit Bio

* As a logged-in user/musician, I want to be able to edit my bio.
  * When I'm on the `/profile/edit` page:
    * I can update my personal information.
      * So that I can keep my profile current.

### View Bio

* As a logged-in user/musician, I want my bio to be visible on my profile page.
  * When I'm on the `/profile` page:
    * I can see my bio displayed.
      * So that others can learn more about me.