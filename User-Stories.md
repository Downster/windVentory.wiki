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
         * I would like to be able to include the site name, the client, the amount of teams at the jobsite and the latitude and longitdue of the jobsite upon creation


## Viewing Job Sites
* As a logged in user, I want to be able to view the Job Sites that have been posted.

   * When I'm on the /jobsites page:
      * I can view Job Sites that have been posted so that I can join the Job Sites that were posted by other users.

* As a logged in user, I want to be able to view my specific Job Site and its inventory
   * When I'm on the /jobsites/:id page:
     * I can view the inventory of the Job site by default so I can monitor the inventory at my current jobsite


* As a logged in user, I want to be able to view my specific Job Site and its users
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites members by clicking on the members button in the navigation area on the left so I can send users messages

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites teams
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites teams by clicking on the teams button in the navigation area on the left so I can view the current teams and join a team

* As a logged in user  who is part of a jobsite, I want to be able to view my specific Job Sites notes
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites notes by clicking on the notes button in the navigation area on the left so I can view the current notes of the job site I am at

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites events
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites events by clicking on the events button in the navigation area on the left so I can view the current events

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites chats
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites chats by clicking on the chats button in the navigation area on the left so I can view the job site chat 

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites weather
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites weather by clicking on the weather button in the navigation area on the left so I can view the job site weather 

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites towers
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites towers by clicking on the weather button in the navigation area on the left so I can view the job sites towers

### Updating Job Sites
* As a logged in user, I want to be able to edit my Job Site by clicking an Edit button associated with the Job Site anywhere that Job Site appears.
   * When I'm on the /jobsites, or /jobsites/:id pages
      * I can click "Edit" to make permanent changes to Spots I have posted so that I can fix any errors I make in my Job Site information.

### Deleting Job Sites
* As an admin user, I want to be able to delete a Jobsite by clicking a Delete button associated with the Job Site anywhere that Job Site appears.
   * When I'm on the /jobsite, or /jobsite/:id pages
     * I can click "Delete" to permanently delete a Job Site I have posted. So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Teams
### Create Team

* As a logged in user who is part of a job site, I want to be able to create a Team.
   * When I'm on the /jobsites/:id/teams page:
      * I can create a new team. So that I can see my teams inventory, my teammates, team notes, and team events

### Viewing Teams
* As a logged in user, who is part of a jobsite I want to be able to view my team inventory.
   * When I'm on the /jobsites/:id/teams/materials page:
      * I want my teams inventory to be displayed so that I can track my inventory

* As a logged in user, who is part of a jobsite I want to be able to view my team members
   * When I'm on the /jobsites/:id/teams/members page:
     * I can view all my team members, and have the option to view their profile so I can see their preferences, increasing my work productivity

* As a logged in user, who is part of a jobsite I want to be able to view my teams notes
  * When I'm on the /jobsites/:id/teams/notes page:
    * I can view all my teams notes, and who created it

* As a logged in user, who is part of a jobsite I want to be able to view my teams events
  * When I'm on the /jobsites/:id/teams/events page:
    * I can view all my teams events, their due date and who created it


### Updating Teams
* As a logged in user who is a part of a jobsite, I want to be able to edit my Team by clicking an Edit button associated with the Team.
   * When I'm on the /jobsites/:id/teams page:
     * I can click "Edit" to make permanent changes to the team I have created so that I can fix any errors I make in my Bookings.


### Deleting Teams
* As a logged in user who is a part of a jobsite, I want to be able to delete my Team by clicking a Delete button associated with the team.
    * When I'm on the /spots/:id/teams page:
       *I can click "Delete" to permanently delete a Booking I have posted so that when my team is not on the jobsite, or the job is finished I can remove the team.


# Materials
### Create Reviews

# Weather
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
