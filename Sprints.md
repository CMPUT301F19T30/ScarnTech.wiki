Here we will organize our weekly sprints, including:
  - Links to the relevant material in the backlog where a more in-depth breakdown can be found in the 
    projects backlog
  - Checklist which breaks down each members responsibilities
  - On completion, the first letter of the team member will be put in the check box
  - Jarrod [J], Steven [S], Andrew [A], Zhentao [Z] 

### Sprint #1:
* [J + A] U.I. for login page
* [J + S] U.I. for creating a new account
* [J] U.I. for posts
* [J] U.I. for creating a post
* [J] Connecting project to Firebase
* [ALL] Creating skeleton of all classes to be used
* [Z] Update backlog to account for new changes

### Sprint #2:
* [Z + J] Create list of emotional states as well as associate emoticons and color (Had working but removed temporarily)
* [Z] Update Storyboard Sequence and Interface Mockups (Waiting to finalize all U.I before updating)
* [S] Add more inputs to create new account activity for authentication 
* [S] User class structure
* [J] Mood class structure
* [A] Database authentication / security on Firebase side
* [A] Database authentication / security on App side 
* [S] Login & User Creation Conditionals (User name exists, bad password, ect.)
* [S] Implementation of class user with making posts
* [J] Adding user tag to post (leading to adding friends)
* [Z] Junit testing for all classes
* [A] Update UML
* [ALL] Updated file structure, renamed classes, methods, variables as well as reconstructed code

### Sprint #3:
From Sprint #2
* [ALL] Javadoc each class w/ short explanation and current functionality
* [S + A] Add more inputs to create new account activity for authentication 
* [Z + J] Create list of emotional states as well as associate emoticons and color (Had working but removed temporarily)
* [J] Select time when creating a "post"
* [Z] Kill activities through app flow

Moving forward to Sprint #3
* [J] UI to see full mood/ location from a post on click
* [A] Adding Location functionality
* [J] Adding image functionality
* [J] Fragment for long click to show more information or edit/delete depending on if its a personal or other user post
* [J] User deletion method of a post (Only there own posts under edit section on long click)
* [A] BUG TO FIX: after logging out, the back button will log back in. 

### Sprint #4
From Sprint #3:
* [J] Adding image functionality 
   - Creating multiple posts quickly makes it think some have pictures
   - Exiting camera or gallery crashes app (catch something on camera exit?)
   - Permissions on Camera
* [A] No location on initial use of app
* [Z] Google verification
* [J] Adding username to each post (Apply to profile + edit/view frag.)
* [J] Home screen "posts list" not fitting the screen 

Moving Forward to Sprint #4:
* [S] Sending a "friend request" through the app
* [S] Firebase side of sending a "friend request"
* [S] U.I. to send / receive a friend request
* [A] Filter by who your following (Only most Recent and only on home page)
* [A + S] Filter by Emotional State (Both profile and home)
* [S] Check for unique username as well
* [S] Conditionals for following

### Sprint #5:
From Sprint #4:
* [J + A] Fitting posts to screen perfectly
* [S] Adding tab for notifications (Search / Notifications)
* [J] Activity to see a users profile and most recent post (From clicking username on View Fragment)
* [J] Removing calendar for scroll-able and splitting the lower half of Post (Make all scroll-able)
* [A] One pin per person

Moving Forward to Sprint #5:
* [Z] Javadoc each class w/ short explanation (Build on html)
* [Z] Junit Test Cases (objects)
* [J] Junit Test Cases (UI use expresso)
* [J + Z] Updating Backlog
* [J] Updating Glossary
* [A] Updating UML
* [J] Updating Progress
* [ALL] Updating Sprints
* [Z] Updating Storyboard
* [S] Updating User Interface Design
* [ALL] Updating User Stories
* [ALL] Planning presentation

### Extra:
* [ ] Changing fonts and background / styling
* [ ] Hyperlinking location in a post to the map  (to google maps)
* [ ] Security rules for data requests on FireBase
* [ ] Settings for user to choose display name as "Username" or personal name 
* [ ] Draw custom emoji's
* [ ] Allowing user to create there own emotional state
* [ ] Updating location in profile + images(In the edit fragment)
* [ ] Progression to promote usage and adding more customization to user profile and posts
