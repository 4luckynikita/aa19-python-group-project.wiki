# BeatRate Feature List

### Our project, BeatRate, is a music review platform where users can review albums. Musicians can create profiles to share their music and albums. BeatRate connects fans with their favorite artists and enhances music discovery and interaction.

## BeatRate has two different types of User accounts.  One is a regular user and one is a musician user.  Below, we specify the differences between the two account types.  Required info for each user type is different depending which type of user they signup as.

## 1. New user creation, log in, log out, and guest/demo login for both non-musician users.

* Users can sign up, log in, and log out.
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (posting reviews for albums and viewing any page other than the landing page).
* Logged in users are directed to the home page
* Logged out users are directed to the landing page
* Signup info for non-musician user: username, email, password, first name, last name, description, and image url

## 2. New musician creation, log in, log out, and guest/demo login

* Musicians can sign up, log in, and log out.
* Musicians use a demo log in to try the site.
* Musicians can't use certain features without logging in (editing, deleting, managing profile, and viewing any page other than the landing page).
* Musicians are directed to their musician profile page on log in and the home page on sign up.
* Logged out Musicians are directed to the landing page.
* Signup info for musician user: musician/band name, email, password, description, genre, and image url

## 3. Reviews

* Logged in non-musician users can post a review for albums.
* Logged in non-musician users can edit their own reviews.
* Logged in non-musician users delete their own reviews.
* All users can view all reviews for all albums when visiting musicians profile
* After adding a review for an album, the page reveals reviews for that album when submitting review
* While on musician profile, clicking on the musician's album, reveals reviews for only that album

## 4. Albums

* Logged in musicians can add albums to their profile page
* Logged in musicians can edit their own albums.
* Logged in musicians can delete their own albums.
* All albums are viewable on the musicians profile page

## 5. Songs

* Logged in musicians can add songs to albums.
* Logged in musicians can delete songs from albums.
* All songs are viewable in each album on the musicians profile page by any user