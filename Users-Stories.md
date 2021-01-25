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