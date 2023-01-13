# User Stories

## Sign Up
* As a User, I would like to create an account so I can have access to the website’s functionalities.
* A link/button appears in the navigation bar with a label of Sign up(only when not signed in)
* When clicking the button, user will be redirected to signup form or modal 
* After inputting valid information, the User’s account will be created and the user will be logged in (allows access to site’s functionalities)
* User is then redirected to main page
* The navigation bar will change and the user will have some indication that the user has successfully logged in.

## Login 
* As a User, I would like to log in with my valid credentials and gain access to the site’s functionalities. 
* A link/button appears in the navigation bar with a label of Sign up(only when not signed in)
* When clicking the link/button the user is redirected to a login form. 
* After entering valid credentials, the user will be redirected to the main page and the navigation bar will change to the user’s personal channels and messages.
* The user would be allowed to view, edit, create, delete items where appropriate and given the user has the necessary permissions (such as the User is the owner/admin of the channel or a member with necessary permissions)

## Logout
* As a User, I would like to be able to safely and securely logout of my account such that my account will not be accessed without my knowledge.
* A link/button appears in the navigation bar with a label to Logout(only when the user is already sign in)
* When clicking the link/button, the user will be logged out of the account and be redirected to the home page.
* When refreshing the page or traveling to other pages the user does not appear to be logged in 
* The logged out user can log in with a separate account without issue.

## Logged In User(owner)
* As a logged in user and Owner of a server, I would like to be able to edit the information of the server including the name and member list. 
* Only the owner of the server, while logged in, would be able to edit information on the server.
* Owner can edit server name , memberlist, change privacy restrictions on channels, and delete the server
* Logged in User(moderator/admin of server)
* As a moderator/admin of a server, I would like to be able to edit the memberlist and change privacy restrictions on channels within the server.
* Logged in users with correct authorizations can edit the memberlist and change privacy restrictions on channels
* Logged in users will not be allowed to delete the server or change the name of the server

## Error Handling on Login/Signup
* As a Developer, I want to validate the Login/Signup forms being submitted so my users will have a good experience when using my application.
* For LogIn form: If the username/password combination is wrong, or the user does not exist the login fails. 
* A message will display to the end user indicating credentials invalid
* For Signup form: If the username/email already exists, or if validation errors are present
* A message will display above the form indicating the fields that are invalid
