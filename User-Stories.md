# Users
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
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

# Friends

### Friends List

* As a logged in user, I would like to be able to connect with my friends who are also PixelPal users.
  * When viewing my friends list in the direct messages section, the 'All' section should show a list of all 
    users who I have sent a friend request to and they have accepted or who I have accepted friend requests 
    from
  * The friends list should have a 'Pending' section that shows all pending friend requests I have receive 
    and sent
  * The friends list should have an 'Add Friend' section that allows you to send a friend request to a user by 
     using their username

# Server
### Create a Server 

* As a logged in user, I want to be able to create a server via a "+" button in the side bar. This opens a form with options to select the type of server to create. 
  * When I don't provide a valid type and name for my server, the "Create" button remains disabled 
* When I create a new server, it is added first to my list of servers, after "Direct Messages" (see below). 
* If I don't provide an image for my new server, a default image is used. 
* While on any page of the site:
  * I can view my servers in the sidebar 

### View a Server 

* As a logged in user, I want to be able to view all my servers in a side bar. 
  * The servers show their uploaded icon image. If no image is provided, I want a default image to appear. 
* While on any page of the site: 
  * The server side bar remains present 

### View Direct Messages 

* As a logged in user, I want to be able to view my "Direct Messages" server as the first option in the side bar. 
* My "Direct Messages" server redirects to a page with each individual one-to-one server / direct message 
  * While on any page of the site:
    * My "Direct Messages" server always appears as the first option in my side bar 

### Edit a Server 

* As a logged in unauthorized user, I am unable to view "Server Settings" 
* As a logged in authorized user, I am able to select "Server Settings" from a menu to edit my server. The menu appears when right-clicking on my server icon

### Delete a Server 

* As a logged in unauthorized user, I am unable to view "Server Settings" 
* As a logged in authorized user, I am able to select "Server Settings" from a menu. The menu appears when right-clicking on my server icon. 
  * Under "Server Settings," I can click a button which opens a form to delete my server. 
    * The form's delete button remains disabled until I match the server name that needs to be deleted. 


# Channel
### View my Channels
 
* As a logged in user, I can view all the channels in my server once I select a specific server. 

### Create a Channel 

* As a logged in user, I want to be able to create a channel via a "+" button in my navigation bar. This opens a form with options to select the type of channel and name of my new channel.  
  * When I don't provide a valid type and name for my server, the "Create Channel" button remains disabled 
* When I create a new channel, it is appended the end of my list of channels.  

### Update a Channel 

* As a logged in and authorized user, I want to be able to update my channel settings.

### Delete a Channel 

* As a logged in and authorized user, I want to be able to delete my channel from within channel settings. 

# Messaging
### View Server and Direct Messages

* As a logged in user, I can view all messages in all channels of servers I am a member of and in all of my direct messages.

### Create a Message 

* As a logged in user I want to be able to create messages in servers that I am a member or and in direct messages with my accepted friends.
* Messages show up for other users that can view it right after it has been sent (Live Chat).

### Update a Message

* As a logged in and authorized user, I want to be able to edit messages that I created in servers I am a member of and direct messages.

### Delete a Message

* As a logged in and authorized user, I want to be able to delete messages that I created in servers I am a member of and direct messages.


# Emojis / Reaction
### Read all emojis

* As a logged in user, I want to click on a button and see all emojis available to me to input in chat or as a reaction.
 
### Create a reaction with an emoji

* As a logged in user, I want to click on an emoji within the read-emoji menu and create a reaction on any message
* As a logged in user, I want to be able to input an emoji into a message 

### Remove an emoji reaction 

* As a logged in user, I want to be able to remove an emoji from my messages by clicking on the reaction. 

### Bonus - Create an emoji 
* As a logged in user, I want to be able to upload an image for an emoji for personal use in reactions. (AWS)

