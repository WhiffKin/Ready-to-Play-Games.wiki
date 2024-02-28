# Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter a username, first name, last name, an email, a password, a profile pic and a bio on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the 
site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage to view different characters and campaign templates.
      * So that I can easily log out to keep my information secure.
# Campaigns
### Create a campaign
* As a logged in user, I want to be able to create a campaign from a form.
  * When I'm on the create campaign page: 
    * I can select the campaign template from a list of my favorites or a search function.
    * I can give the campaign a unique name for my account.
  * When I enter incomplete or wrong form data:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
### Viewing My Campaigns
* As a logged in user, I want to read the campaigns I am currently running.
  * When I'm on the ```/my-campaigns``` page:
    * Selecting a campaign on this page reveals more data about the campaign to ensure I'm choosing the right one.
### Editing my Campaign
* As a logged in user, I want to be able to update the campaigns I am currently running.
  * When I'm on the ```/my-campaigns/:id``` page:
    * I can click "Commit Changes" button to update the campaigns name.
### Deleting my Campaign
* As a logged in user, I want to be able to delete the campaigns I am currently running.
  * When I'm on the ```/my-campaigns/:id``` page:
    * I can click "Delete Campaign" button to delete it.
# Templates
### View Templates
* As an unregistered and unauthorized user, I want to be able to view all template forms.
  * When I'm on the '''/templates''' page:
    * Templates are shown to me in a grid.
### Create Template
* As a logged in user, I want to be able to create a template for a campaign.
  * When I'm on the ```/create-template``` page:
    * I can select rooms from a list of rooms with a search function.
      * With a room selected I can select or create Items for the room.
      * With a room selected I can create a skill check around a decoration.
    * If I can't find a room I like I can click a "Create New Room" button
# Rooms
### View Rooms
* As an unregistered and unauthorized user, I want to be able to view all rooms.
  * When I'm on the ```/rooms``` page:
    * Rooms are shown to me in a grid.
### Create Rooms
* As a logged in user, I want to be able to create a room for a template.
  * When I'm on the ```/create-room``` page:
    * I can provide images for rooms and choose their locations within the room.
# Items
### View Items
* As an unregistered and unauthorized user, I want to be able to view all items.
  * When I'm on the ```/items``` page:
    * Items are shown to me in a grid.
### Create Items
* As a logged in user, I want to be able to create a item for a template.
  * When I'm on the ```/create-item``` page:
    * I can provide images for items and choose their locations within the item.
# Favorite Campaigns
### View Favorite Campaigns
* As a logged in user, I want to be able to view all my Favorite Campaigns.
  * When I'm on the ```/my-account``` page:
    * Favorite Campaigns are shown to me in a list.
### Favorite a Campaign
* As a logged in user, I want to be add a template to my Favorite Campaigns.
  * When I'm on the ```/templates``` page:
    * I can click a star on a template to add it to my Favorite Campaigns.
### Un-Favorite a Campaign
* As a logged in user, I want to be remove a template from my Favorite Campaigns.
  * When I'm on the ```/my-account``` page:
    * I can click a star on a template to remove it to my Favorite Campaigns.
# Characters
### Create a character
* As a logged in user, I want to be able to create a character from a form.
  * When I'm on the create campaign page: 
    * I can select the character image from a list of default character images.
    * I can give the character a unique name, an alignment, and a class.
    * I can set the base stats for my character
  * When I enter incomplete or wrong form data:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
      * So that I can try again without needing to refill forms I entered valid data into.
### Viewing My Characters
* As a logged in user, I want to read the campaigns I am currently running.
  * When I'm on the ```/my-characters``` page:
    * Selecting a character on this page reveals more data about the character to ensure I'm choosing the right one.
### Editing my Character
* As a logged in user, I want to be able to update my characters.
  * When I'm on the ```/my-characters/:id``` page:
    * I can click "Commit Changes" button to update the characters name, and alignment.
### Deleting my Character
* As a logged in user, I want to be able to delete the my characters.
  * When I'm on the ```/my-characters/:id``` page:
    * I can click "Delete Character" button to delete it.











