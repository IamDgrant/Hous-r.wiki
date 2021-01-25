Login
As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

Questions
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

Acceptance Criteria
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

Sign Up
As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access hous'r.

Questions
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

Acceptance Criteria
Given that I'm a logged-out user and

When I'm on the /login route
Then there will be a login form with an "email" field, a "password" field and a "Login" button to submit the form.

When I try to fill out the form with an invalid email and password combination and press the "Login" button
Then at the top of the form, I will see a red message Invalid user inputs :( please try again.

When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
Then at the top of the form, I will see a red message Invalid user inputs :( please try again.

When I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
Then I will be redirected to my user page at /users/:id(\\d+).
