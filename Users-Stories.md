# Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

# Questions
How will a user login?
User will login via email and password

What routes should we use for login?
User will be directed to a login form via /login route
The form will use a method of POST with an action of /login

Where should the user be redirected after login?
Personal profile page /users/:id(\\d+) that will include User(home).

What happens if the user doesn't exist/enters bad credentials?
Display the message "Invalid user credentials :( Please try again."

Should this story include allowing a user to reset their password?
Not yet -- maybe in a future story

Should logging in use session-based or use token-based authentication?
???

How will we protect from cross-site request forgery?
We will use the csurf package

# Acceptance Criteria
Given that I'm a logged-out user and

When I'm on the /login route
Then there will be a login form with an email and password field and a "Login" button to submit the form.

When I try to fill out the form with an invalid email and password combination and the "Login" button
Then at the top of the form, I will see a red message "Invalid climber credentials :( Please try again."

When I try to fill out the form with a valid email and password and press the "Login" button
Then I will be redirected to my profile page at /users/:id(\\d+) route.

When I try to navigate to any route on GoodTrees
Then I will be redirected to the /login route
Given that I am a logged-in user

When I refresh a page
Then I will still be logged in and stay on that page

# Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access hous'r.

# Questions
Will the user enter a username and an email address to signup?
User will enter a First Name, Last Name, Age, Email and password to signup.

Will we confirm their password during signup?
No

What route should we use for signup?
User will be directed to a signup form via /sign-up route
The form will use a method of POST with an action of /sign-up

Where should the user be redirected after signup?
Personal profile page /users/:id(\\d+).

Will we allow OAuth authentication via a third party?
Stretch Goal - yes but will be using sessions object in MVP

What happens if the user with the username or email already exists?
Use express middleware to send error to a front end error display text field

What happens if the user enters the wrong password confirmation?
Use express middleware to send error to a front end error display text field

How will we protect from cross-site request forgery?
We will use the csurf package

# Acceptance Criteria
Given that I'm a logged-out user and

When I'm on the /login route
Then there will be a login form with an "email" field, a "password" field and a "Login" button to submit the form.

When I try to fill out the form with an invalid email and password combination and press the "Login" button
Then at the top of the form, I will see a red message Invalid user inputs :( please try again.

When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid user inputs :( please try again.

When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to my user page at /users/:id(\\d+).

# Nav Bar
As a logged in user, I want to see a Nav Bar at the top of the page, so I can navigate between pages and logout.

# Questions
What will the nav bar allow the user to do?
Navigate between pages and logout

Which pages will there be links to in the nav bar?
"You" /users/:id(\\d+), "Explore" /explore/, and as a stretch goal, "Search Field" /search, Upload button to upload photos and user button with drop down options

How will the links be made?
Using anchor tags with an href to the corresponding page.

How will the nav bar allow a user to logout?
Using an anchor tag with an href to /logout

When a user clicks the logout button, what page will they be redirected to?
First to /logout to handle the logout, and that route handler will redirect them to /login

How will the nav bar be created?
Using an unordered list.

Will there be anything else on the nav bar outside of the links?
Before the links, it will have the hous'r logo.

# Acceptance Criteria
Given that I am a logged-in user

When I click logout
Then I will be redirected via the href on the anchor tag to /logout and that route handler will log me out and redirect me to /login

When I click on "You"
Then I will be redirected via the href on the anchor tag to /users/:id(\\d+) using their own id.

When I click on "Explore"
Then I will be redirected via the href on the anchor tag to /search

# Explore
As a logged in user I want to view a list of photos so that I can find new photos that might interest me.

# Questions

How many photos will the user be able to see on the screen at a time?
All photos will be visible as they scroll, but it will depend on mediascreen size, potentially 16 as a good starting point

What information will users be able to see on photos in the list?
Basic information including name and cityState, like button, comment button
The photo of the house will be an anchor with an href to the detailed view of that tree (/trees/:id(\\d+)).

How will the photos be ordered?
Photos will be ordered by PK as a default, search and filter options will be a stretch goal.

What route is used to view photos?
A GET request to /photos

What happens when a user clicks on a specific tree?
The user is redirected to the detailed photo view at /photo/:id(\\d+)

# Acceptance Criteria
Given that I am a logged-in user

When I use the option to view photos
Then a list of all photos shows up ordered by PK showing each photo name, cityState, likes and comments button.

When I click on a specific photo
Then I will be redirect to /photo/:id(\\d+)

View Specific Photo
As a logged in user I want to view a list of photos so that I can find new photos that might interest me.

# Questions

What information will be available on the detailed photo view?
Photo Name (name)
Number of views, Number of faves, Number of comments
When photo was taken.
A detailed description of the photo itself.
The user name (userName, with an anchor and href to that user's page /users/:id(\\d+)) of the user who created the photo.
Buttons to follow user.
An unordered list of all connected comments
Each comment will show user (reviewer) and the comment text.

# Acceptance Criteria
Given that I am a logged-in user

When I am viewing a specific photo
Then I will see the photo at /photos/:id(\\d+) that shows name, description, userName, buttons to follow, and all connected comments. Each coment will show user and reviewText.

# Post Photo
As a registered user, I want to add new photos to the site, so that I and others can comment them and add them to our favorites.

# Questions
What route will be used to get to the "post photo" form?
User will be directed to a "Upload Photo" form via the /photos/new route
The form will use a method of POST with an action of /photos

What fields will be shown on the form?
Name (name), add description, add tag, add people, add to album, add to group.
addedBy will be set on the backend to id of user who is logged in and posting new photo

What happens when a user enters invalid credentials?
Use express middleware to send error to a front end error display text field

Where will we redirect a user after posting new photo?
To that detailed view page of the newly created photo (/photo/:id(\\d+))

Is this photo in the user’s "home" by default?
No, but they will have an option to add it in the detailed view of the photo.

How will we protect from cross-site request forgery?
We will use the csurf package

# Acceptance Criteria
Given that I am a logged-in user

When I fill in the post photo form with valid information
Then the new photo appears listed.

When I add invalid or missing information to the form and attempt to submit
Then the form validations fail and return me to the form with an error message.

# Mark photo as"fave"
As a logged-in user I want to be able to click a button so that I can "fave" a photo

# Questions
Where will the buttons be available for a user?
On the detailed view of trees (/trees/:id(\\d+))
Also on the photo itself

How would the page let the user know a photo has been marked as "fave"?
By changing the text and color dynamically without refreshing entire page(AJAX)

How would our app handle updating the database?
Changing the BOOLEAN value to true for “fave” and false for not fave.

Will users be able to mark photos from the discover page?
Marking photos will be available anytime the photo is shown and hovered over.

Will users be able to remove photos from their user "home"?
As a stretch goal, a "remove" button will be available next to photos.

What will happen if a user clicks on "fave" and the photo is already "fave'd"?
A new row in the photos table will not be created, rather it will be changed if they clicked a different button or nothing will happen if it already exists. As such, any time a user clicks one of these buttons, we will have to first check if a connection already exists. If it already exists with the button they clicked, we can send an alert to the browser that says "You have already favorited this photo".

# Acceptance Criteria
Given I am a logged-in user

When I click the “fave” button
Then the hous'r App will use AJAX to update the fave status button by changing the color of house icon to filled in.

When I click either button on a photo that is already favorited
Then either nothing will happen in the database and an alert will be sent to the browser or the row in the photos table will be updated if it is different from what is already there.

# View User Page
As a logged in user, I want to be able to view my own "homepage".

# Questions
How will a user navigate to their own page?
By clicking on "You" in the nav bar.

Should we show something different for a new user because there will be no photos?
When there are no photos, show an extra link in the middle of the page that redirects to /photos with an invitation to "Add/Upload photos".

What will happen when a user clicks on a photo name?
The same thing that happens when they click on a photo name in the /photos view. They will be redirected to the detailed view of the photo at /photos/:id(\\d+).

Will users be able to remove photos?
As a stretch goal, a "remove" button will be available next to photos, only when a user is looking at their own photos. This will remove photos by deleting the coresponding entry in the database with a DELETE request to /photos. The correction row in the table will be found using where with the photoId and userId.

# Acceptance Criteria
Given that I'm a logged-in user and

When I click on the names of photos
Then I will be redirected to that photos detailed page view at /photo/:id(\\d+)

# Comment Photo
As a logged in user, I want to be able to comment photos so that I and others read see my comments.

# Questions
How will a user access the comment form for a photo?
User will click on a comment button which will redirect them to /comments/new

What is included on the comment form for the photo?
Comment text

What type of elements are used for those form items?
commentText: textarea

Where should the user be redirected after commenting?
User will be redirected to the detailed view of the photo they reviewed /photo/:id(\\d+)

How will we protect from cross-site request forgery?
We will use the csurf package

# Acceptance Criteria
Given that I'm a logged-in user and

When I'm on the /comments/new route
Then there will be a comment form with the one field (described above) and a "Submit" button to submit the form.

When I try to fill out the form with empty inputs press the "Submit" button
Then at the top of the form, I will see a red message "Comments fields cannot be empty"

When I try to fill out the form with valid inputs and press press Enter or press the "Submit" button
Then I will be redirected to the detailed view of the photo I reviewed /photo/:id(\\d+)
