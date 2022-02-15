# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
  * When I'm on the `/` page, I can click a `Sign Up` button and a modal will appear. The signup modal will contain a form:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the sign-up form
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into
## Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form
  * When I am on the `/` page, I can click a `Log In` button and a modal will appear. The log in modal will contain a form:
    * I would like to be able to enter my user credentials on a clearly laid out form
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into
## Log Out
* As a logged in user, I can log out of my account so I can ensure that it is not used without my permission
    * When I am on any page and I am logged in, I can click a button in the navigation bar to log out
* When I click the log out button and navigate to a different page, I should remain logged out
* When I am logged out, I can log in with a different account
* When I am logged out, I should be able to log back in

## Demo User Enablement
* As an unregistered and unauthorized user who wants to demo Study Buddy, I can enter the site via a single-button click on the splash page to view features of the website without creating an account

# Places
## Viewing Places
* As an unauthorized or authorized user, I can view all of the places available to book from my search results
* If I want to view a specific place, I can click on the place and be redirected to the `/places/:placeId` to see it's information

## Create a Place
* As an authorized user, I can create a new listing for a place
* I can see a link to create a new listing on the navigation bar
* When I click on the link, I can see a form for creating a new listing 
* When I enter invalid data on the form, the page will inform me of the failed validations and repopulate the form with the valid entries so that I can try again without needing to refill every input field
* I can see a button to submit my listing

## Editing a Place
* As an authorized user, I can edit a place that I have created to update the name, address, or price.
* I should not be able to edit any places that I have not created

## Delete a Place
* As an authorized user, I can delete a place that I have created
* I should not be able to delete any places that I have not created
* When I delete a place, I also delete all of the images inside of it

# Bookings
## Viewing Bookings
* As an authorized user, I can see all of my bookings in one place
* I can view a link to my bookings via the profile dropdown menu
* I should not be able to view other user's bookings

## Create a Booking
* As an authorized user, I can create a booking for a place
* I can see an area on the `/places/:placeId` to create a new booking
* I cannot create a booking for a place that is not available during certain dates
* I will be able to click a button to submit my booking

## Edit a Booking
* As an authorized user, I can edit a booking that I have created to update the dates or number of guests
* I should not be able to edit other user's bookings

## Delete a Booking
* As an authorized user, I can delete a booking that I have created
* I should not be able to delete other user's bookings

# Reviews
## Viewing Reviews
* As an authorized users, I can view all of the reviews for a specific place
* I can see the reviews on the stars on the search results page
* I can view the full reviews on the `/places/:placeId` page

## Creating Reviews
* As an authorized user, I can leave a review for a place
* I will see a button to create a review
* The button will display a form with stars for rating, a text box and a review button

## Edit Reviews
* As an authorized user, I can edit a review that I have created to update the rating or review
* I should not be able to edit other user's reviews 
* I will see a form that has my review prepopulated for me to edit
* I will see a button to submit my edits

## Delete Reviews
* As an authorized user, I can delete a review that I have created
* I should not be able to delete other user's reviews

# Search 
## Creating a Search
* As an unauthorized or authorized user, I can view and use the search bar on the home page to search for open places
* I will be able to see a form to enter a location, dates and number of guests
* When I click submit, I will be directed to a search results page that will show all of the places that match my query 

## Editing a Search
* As an unauthorized or authorized user, I can edit my search by using the search form that is displayed on the search results page
* I will be able to see my previous search query data prepopulated in order to edit it
* I will see a submit button to create a new search and render the new places



