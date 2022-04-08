# User Stories
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality

* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.


### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form. So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.


### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the /signup or /login pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user. So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent questions.So that I can easily log out to keep my information secure.


# Job site

## Create Job Site
* As a logged in user, I want to be able to post new Job sites.
    * When I'm on the /jobsites page:
       * I can create and submit a new Job site so that other users can see my spots.


## Viewing Job Sites
* As a logged in user, I want to be able to view the Job Sites that have been posted.

   * When I'm on the /jobsites page:
      * I can view Job Sites that have been posted so that I can read and interact with and join the Job Sites that were posted by other users.

* As a logged in user, I want to be able to view a specific Job Site and its inventory
   * When I'm on the /jobsites/:id page:
     * I can view the inventory of the Job site by default so I can monitor the inventory at my current jobsite


* As a logged in user, I want to be able to view a specific Job Site and its users
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites members by clicking on the members button in the navigation area on the left so I can send users messages

* As a logged in user, I want to be able to view a specific Job Site and its teams
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites teams by clicking on the teams button in the navigation area on the left so I can view the current teams and join a team

* As a logged in user, I want to be able to view a specific Job Site and its notes
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites notes by clicking on the notes button in the navigation area on the left so I can view the current notes of the job site I am at

* As a logged in user, I want to be able to view a specific Job Site and its events
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites events by clicking on the events button in the navigation area on the left so I can view the current events

* As a logged in user, I want to be able to view a specific Job Site and its chats
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites chats by clicking on the chats button in the navigation area on the left so I can view the job site chat 

* As a logged in user, I want to be able to view a specific Job Site and its weather
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites weather by clicking on the weather button in the navigation area on the left so I can view the job site weather 

When I'm on the /spots/:id page:
I can view the content of the Spot, as well as the associated Reviews and Bookings.
So that I can read and interact with the Spot by adding my own Review or Booking the spot I am viewing.
Updating Spots
As a logged in user, I want to be able to edit my Spot by clicking an Edit button associated with the Spot anywhere that Spot appears.
When I'm on the /spots, /spots/:id, or /users/:id/spots pages:
I can click "Edit" to make permanent changes to Spots I have posted.
So that I can fix any errors I make in my Spots information.
Deleting Spots
As a logged in user, I want to be able to delete my Spots by clicking a Delete button associated with the Spots anywhere that Spot appears.
When I'm on the /spots, /spots/:id, or /users/:id/spots pages:
I can click "Delete" to permanently delete a Spot I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.
Booking
Create Booking
As a logged in user, I want to be able to Book a Spot.
When I'm on the /spots/:id page:
I can Book a Spot if it is available.
So that I can Book a Spot posted by another User.
Viewing Bookings
As a logged out user, I want to be able to view a specific Spot and the associated Bookings.
When I'm on the /spots/:id page:
I can view the content of the Spot, as well as the associated Bookings.
So that I can see the Bookings associated with a specific Spot.
As a logged in user, I want to be able to view a specific Spot and its associated Reviews and Bookings.
When I'm on the /spots/:id page:
I can view the content of the Spot, as well as the associated Reviews and Bookings.
So that I can read and interact with the Reviews and Bookings posted by other Users.
Updating Bookings
As a logged in user, I want to be able to edit my Bookings by clicking an Edit button associated with the Booking.
When I'm on the /spots/:id or /users/:id/spots pages:
I can click "Edit" to make permanent changes to the Booking I have posted.
So that I can fix any errors I make in my Bookings.
Deleting Bookings
As a logged in user, I want to be able to delete my Bookings by clicking a Delete button associated with the Bookings.
When I'm on the /spots/:id or /users/:id/spots pages:
I can click "Delete" to permanently delete a Booking I have posted.
So that when I realize I shouldn't have Booked those dates, I can delete it.
Reviews
Create Reviews
As a logged in user, I want to be able to leave a Review on a Spot.
When I'm on the /spots/:id page:
I can Review a Spot.
So that I can let other users known about my experience.
Viewing Reviews
As a logged out user, I want to be able to view a specific Spot and the associated Reviews.
When I'm on the /spots/:id page:
I can view the content of the Spot, as well as the associated Reviews.
So that I can see the Reviews associated with a specific Spot.
As a logged in user, I want to be able to view a specific Spot and its associated Reviews.
When I'm on the /spots/:id page:
I can view the content of the Spot, as well as the associated Reviews.
So that I can read the Reviews posted by other Users.
Updating Reviews
As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Review.
When I'm on the /spots/:id or /users/:id/spots pages:
I can click "Edit" to make permanent changes to the Review I have posted.
So that I can fix any errors I make in my Reviews.
Deleting Reviews
As a logged in user, I want to be able to delete my Reviews by clicking a Delete button associated with the Review.
When I'm on the /spots/:id or /users/:id/spots pages:
I can click "Delete" to permanently delete a Review I have posted.
So that when I realize I shouldn't have left a Review, I can delete it.
