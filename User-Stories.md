# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` landing page:
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page or a pop out menu for login :
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on `/login` page or a pop out menu for login page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the landing page.
      * So that I can easily log out to keep my information secure.

## Account Profile

* As a logged in user, I want to see details of my profile.
  * While on any page of the site:
    * I can click on my profile picture.
      * So that I can view the information that I have for PinPix.

# Images

## Create Image Post
* As a logged in user, I want a button to add a new image.
  * While I'm anywhere on the website:
    * I can upload an image and enter details about it.
      * So that I can share art and different aesthetics with people.

## Viewing Image Post
* As a logged in _or_ logged out user, I want to be able to see most recently uploaded pictures.
  * While I'm on `/explore` page:
    * I can see recently uploaded pictures.
      * So that I can enjoy art that people like.

## Editing Image Post
* As a logged in user, I want to be able to edit the description of an image post.
  * While I'm on `/images/:imageId` page:
    * I can click a button to that will allow me to edit my image's description and tags.
      * So that I can make changes when I feel like it.

## Delete Image Post
* As a logged in user, I want to be able to edit the description of an image post .
  * While I'm on `/images/:imageId` page:
    * I can click a button to that will allow me to delete my image.
      * So that I can remove images when I feel like it's not appropriate for the website.

# Collections

## Create Collections
* As a logged in user, I want to group my collections together.
  * While I'm on `/collections`:
    * I can click a button to create a new collection of images.
      * So that I can group images together based on vibes.

## Viewing Collections
* As a logged in _or_ logged out user, I want to see collections of images.
  * While I'm on `/collections` page:
    * I can see a list of collections I've made.
      * So that I can enjoy art of the same genre/vibe.

## Editing Collections
* As a logged in user, I want to be able to edit the title and tag of my collection.
  * While I'm on `/collection/:collectionId` page:
    * I can click a button to that will allow me to edit my collection's title and tags.
      * So that I can change it if I feel differently about my collection.

## Delete Image Post
* As a logged in user, I want to be able to edit the description of an image post .
  * While I'm on `/collection/:collectionId` or `/collection` page:
    * I can click a button to that will allow me to delete my collection.
      * So that I can remove the collection if I'm not feeling that collection anymore.

