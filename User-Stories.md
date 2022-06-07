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
     * I can click on a Demo User button to log me in and allow me access as an admin user. So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent questions.So that I can easily log out to keep my information secure.


# Job site

## Create Job Site
* As an admin user, I want to be able to post new Job sites.
    * When I'm on the /jobsites page:
       * I can create and submit a new Job site so that other users can see my spots.
         * I would like to be able to include the site name, the client, the amount of teams at the jobsite and the latitude and longitdue of the jobsite upon creation


## Viewing Job Sites
* As a logged in user, I want to be able to view the Job Sites that have been posted.

   * When I'm on the /jobsites page:
      * I can view Job Sites that have been posted so that I can join the Job Sites that were posted by other users.

* As a logged in user, I want to be able to view my specific Job Site and its inventory
   * When I'm on the /jobsites/:id/inventory page:
     * I can view the inventory of the Job site by default so I can monitor the inventory at my current jobsite


* As a logged in user, I want to be able to view my specific Job Site and its users
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites members by clicking on the members button in the navigation area on the left so I can send users messages

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites teams
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites teams by clicking on the teams button in the navigation area on the left so I can view the current teams and join a team

* As a logged in user who is part of a jobsite, I want to be able to view my specific Job Sites weather
  * When I'm on the /jobsites/:id page:
     * I can view the Job sites weather by clicking on the weather button in the navigation area on the left so I can view the job site weather 


### Updating Job Sites
* As an admin user, I want to be able to edit my Job Site by clicking an Edit button associated with the Job Site anywhere that Job Site appears.
   * When I'm on the /jobsites, or /jobsites/:id pages
      * I can click "Edit" to make permanent changes to Spots I have posted so that I can fix any errors I make in my Job Site information.

### Deleting Job Sites
* As an admin user, I want to be able to delete a Jobsite by clicking a Delete button associated with the Job Site anywhere that Job Site appears.
   * When I'm on the /jobsite, or /jobsite/:id pages
     * I can click "Delete" to permanently delete a Job Site I have posted. So that when I realize I shouldn't have publicly said something, I can easily remove it.


# Teams
### Create Team

* As a logged in user who is part of a job site and a lead or higher I want to be able to create a Team.
   * When I'm on the /jobsites/:id/teams page:
      * I can create a new team. So that I can see my teams inventory, my teammates, team notes, and team events

### Viewing Teams
* As a logged in user, who is part of a jobsite I want to be able to view my team inventory.
   * When I'm on the /jobsites/:id/teams/materials page:
      * I want my teams inventory to be displayed so that I can track my inventory

* As a logged in user, who is part of a jobsite I want to be able to view my team members
   * When I'm on the /jobsites/:id/teams/members page:
     * I can view all my team members, and have the option to view their profile so I can see their preferences, increasing my work productivity


### Updating Teams
* As a logged in user who is a part of a jobsite and a lead or higher, I want to be able to edit my Team by clicking an Edit button associated with the Team.
   * When I'm on the /jobsites/:id/teams page:
     * I can click "Edit" to make permanent changes to the team I have created so that I can fix any errors I make in my Bookings.


### Deleting Teams
* As a logged in user who is a part of a jobsite and a lead or higher, I want to be able to delete my Team by clicking a Delete button associated with the team.
    * When I'm on the /spots/:id/teams page:
       *I can click "Delete" to permanently delete a team I have posted so that when my team is not on the jobsite, or the job is finished I can remove the team.


# Materials

### Add materials
* As a member of a jobsite I would like to be able to add materials to my jobsite or team inventory.

### Update materials
* As a member of a jobsite I would like to be able to update materials in my jobsite or team inventory.

### View materials
* As a member of a jobsite I would like to be able to view materials in my jobsite or team inventory.

### Delete materials
* As a member of a jobsite I would like to be able to remove materials in my jobsite or team inventory.


# Chat

### Viewing Chat
* I would like to be able to view my team and job site chats by clicking an easy to access link on the left of the page

### Creating Chats
* If i am the lead of my team or the supervisor at a job site I would like to be able to create a chat room for my team/job site

### Editing Chats
* If I am the lead of my team or the supervisor at a job site I would like to be able to edit the name of my chatroom

### Deleting Chats
* If I am the lead of my team or the supervisor at a job site I would like to be able to delete a chatroom

### Live Chat
* I would like to be able to create, read, update and delete any messages I send in the chatroom and have them update instantly.

# Bonus FEATURES BELOW


# Weather

### Viewing Weather

* As a logged in user who is a part of a jobsite I would like to be able to view the weather at my jobsite
   * When I'm on the /jobsites/:id/weather page:
      * I can view the current and forecasted weather for my job site including temperature, humidity, sunrise and sunset




