# Users

## Sign Up

* As a User, I would like to create an account so I can have access to the website’s functionalities.
    * A link/button appears in the navigation bar with a label of Sign up(only when not signed in)
      * When clicking the button, user will be redirected to the /signup page	
      * I would like to be able to enter my username, email, and password on an intuitive form
I would like the website to create my account upon completion of the sign-up form and log me in
When I enter invalid data on the sign-up form
    * I would like the website to inform me on what validations I failed to pass
      * So that I may correct them with valid data entries.


## Login 

* As a registered and unauthorized user, I would like to log in with my valid credentials and gain access to the site’s functionalities via a log-in form. 
  * When I’m on the /login page
    * I would like to be able to enter my email and password on a intuitive form
    * After entering valid credentials, I would like the website to log me in 
      * So that I can access the site’s functionality
  * When I enter invalid data on the log-in form
    * I would like the website to inform me that my credentials entered were incorrect
    * So that I may correct them with valid data entries.

## Demo User

* As a registered and unauthorized user, I would like an easy to find and clear button on both /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
  * When I’m on either /signup or /login pages:
    * I can click on a Demo User button to allow me access as a normal user:
      * So that I can test the site’s features and functionality without needing to stop and enter credentials


## Logout

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash home page
  * When refreshing the page or traveling to other pages
    * I will not appear to be logged in 

# Servers

## Create Servers

* As a logged-in user, I want to be able to create new servers.
  * When I’m logged in,  a create server button will be visible within the navbar. 
This will bring up a create server modal
  * I can create and submit the server
    * So that I can create a community for like-minded users

## Viewing Servers

* As a logged-in user, I want to be able to view all servers I am a member of. 
When I’m on the /servers/@me page:
  * I can view all of my servers within the left navbar
    * So that I can access all of my channels and interact with other users. 

## Updating Servers

* As a logged-in user, I want to be able to edit my servers by clicking an edit button associated with the server. 
  * When I’m on the /servers/:serverId page:
    * An edit server button will be available in the top left dropdown menu
    * I can click "Edit" to make permanent changes
      * So that I can fix the mistakes in my server. 

## Deleting Servers

* As a logged-in user, I want to be able to delete my server by clicking a delete button associated with the server. 
  * When I’m on the /servers/:serverId page:
    * I can click the delete button to permanently delete my servers.
      * So that I can remove outdated or unnecessary channels when I need to. 

# Messages

## Read Messages

* As a logged-in user, I want to be able to see the messages that I have sent and received.
  * Logged in users are able to view all the messages between them and another user.

## Send Messages
  * As a logged-in user, I want to be able to send messages to other users.
    * Logged in users are able to send messages to other users by userId.

## Edit Messages
* As a logged-in user, I want to be able to fix any mistakes I have on sent messages.
  * Logged in users are able to update messages that they have previously sent.

## Delete Messages
* As a logged-in user, I want to be able to delete messages I have sent.
  * Logged in users are able to delete messages that they have sent.

# Pinned Messages

## Read Pinned Messages

* As a logged-in user, I want to be able to see the messages that were pinned to a channel
  * Users will be able to view pinned messages within channels they are apart of

## Add Pinned Messages

* Owners or admins of the server will have the authority to pin certain messages to a channel
  * Owners/Admins will be allowed to pin messages to channels

## Delete Pinned Messages

* Owners or admins will be allowed to remove the messages that were pinned to a channel
  * Owners/Admins will be allowed to remove pinned messages.

# Channels

## Create Channel

* As a logged-in user, I want to be able to create new channels within my server
  * When I’m on the /servers/:serverId page:
    * I can create and submit a new channel.
      * So that I can create a space to talk with other users. 

## Read Channel

* As a logged-in user, I want to be able to view my server’s channels. 
  * When I’m on the /servers/:serverId/:channelId page:
    * I can view all the messages within that are part of the server.
      * So that I can read and interact with the thoughts of other users.
  * When I’m on the /servers/:serverid page:
    * I can view all the servers within the channel 
      * So that I can choose which server to interact with. 

## Edit Channel

* As a logged-in user, I want to be able to edit my channels by clicking an edit button associated with the channel. 
  * When I’m on the servers/:serverId/:channelId page:
    * An edit channel button will be available next to the channel button
    * I can click "Edit" to make permanent changes
      * So that I can fix the mistakes in my channel. 

## Delete Channel

* As a logged-in user, I want to be able to delete my channels by clicking a delete button associated with the channel. 
  * When I’m on the servers/:serverId/:channelId page
    * I can click the delete button to permanently delete my channels.
    * So that I can remove outdated or unnecessary channels when I need to.

# Search

## Create Search

* As a logged-in user, I want to be able to create search filters to view the information in my server channels and direct messages.
  * When I’m on the servers/:serverId/:channelId or /servers/@me page:
    * I can use the search bar to write and submit search queries.
    * So that I can view specific messages that are inside my server/messages/

## Read Search

* As a logged-in user, I want to be able to view the results of my search. 
  * When I’m on the servers/:serverId/:channelId or /servers/@me page:
    * I can see the results of my search query
      * So that I can interact with the messages I queried for. 

## Delete Search

* As a logged-in user, I want to be able to undo/delete my search once I have finished.
  * When I’m on the servers/:serverId/:channelId or /servers/@me page:
    * I can delete the search parameters for my query.
      * So that I can undo the search query and view all messages.
