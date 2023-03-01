# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.


---------------------

## Leagues

### Create a League
* As a logged in user, I want to be able to create a league with variable rule sets so that I can compete with my friends.
  * I would like to be able to enter league details on a clearly laid out form.
    * I would like the website to take me to the league upon completion of the form.

### Edit and Delete a Server
* As a League Owner, I want to be able to edit and delete my own leagues so that I can manage them.
  * I would like to be able to edit league details on a clearly laid out form.
    * I would like to be returned to the home-page upon deletion of a league

### View Leagues
* As a logged in user, I want to be able to view my joined leagues so that I can see which ones I'm a part of.
  * I also want to be able to view all leagues that I can potentially join

-----------------------

## Teams

### View Teams
* As a manager, I want to be able to see the team that I enter into a league.

### Create a Team
* As a team manager, I want to be able to create a team so that I can win the world cup.
  * I would like to be able to enter team details on a clearly laid out form.
    * I would like the website to take me to my team upon completion of the form.


### Edit and Delete a Team
* As a team manager, I want to be able to edit and delete my own teams so that I can manage them.
  * I would like to be able to edit team details on a clearly laid out form.


-----------------------

## Player Transfers

### View Players
* As a manager, I want to be able to see the player info on the transfer market before transfering them in.

### Transfer a player in
* As a team manager, I want to be able to transfer players in to my teams.
  * I would like to be able to bring them in the right position.


### Remove players from team and get their points based on matchday
* As a team manager, I want to be able to edit and delete my own transfers so that I can manage them.
  * I would like to be able to gain points depending on how players performed on given matchdays.
  * I would like to transfer players out of my team if I want to replace them.

-----------------------

## Leaderboards

### View leaderboards
* As a manager, I want to be able to see the teams in the league I am competing against so I know what performance to aim for.

### Add team to leaderboard
* As a manager, I want to be able to add my team to a league's leaderboard if I compete in that league.

### Edit and Delete a Leaderboard
* I want to see my leaderboard's updated dynamically as new team's score points in the league and swap positions.

### Delete a Leaderboard
* As a manager, I want to see my team's records removed from the leaderboard if the team is deleted.
  * If I own a league, and delete it, I want the leaderboard to be deleted as well.
