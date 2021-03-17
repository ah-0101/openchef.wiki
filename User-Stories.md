## Login

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

### Questions
* Will the user enter a username or an email address to login?
  * User will login via email and password
* Where should the user be redirected after login?
  * User will be redirected to a ‘/dashboard’ page
* What happens if the user doesn't exist yet?
  * Users will be redirected to the login/sign-up page to create an account and interact with the site.
* What happens if the user enters the wrong password?
  * Display the message Invalid Login.
* Should logging in use session-based or use token-based authentication?
  * We will use token based authentication. -------------verify----------------

### Acceptance Criteria
* When I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid Login.
* When I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
  * Then at the top of the form, I will see a message indicating an invalid email.
* When I try to fill out the form with a valid email and password and press Enter or press the "Login" button
  * Then I will be directed to the home '/dashboard' page.

## Logout

As an authorized user, I want to be able to log out of the website by clicking a button in order to end my current session.

### Questions
* Where will the user who logs out be redirected?
  * A logged out user will be redirected to `/` homepage.
* How will the user know they are logged out after clicking the logout button?
  * The user will be redirected to the login/signup page

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the website.

### Questions
* What features are accessible to a user who is not logged in?
  * The user will have access to view the site but will be blocked from posting, voting, or using profile features. 
* Will the user enter a username and an email address to signup?
  * Yes, the user will enter both. 
* Will we confirm their password during sign up?
  * Yes, their passwords will need to match
* What routes should we use for signup?
  * The route `/` will act as the sign up page
* Where should the user be redirected after signup?
  * The user will be redirected to `/` the homepage
* Will we allow OAuth authentication via a third party?
  * No, authentication will be made via the site and not using a third party.
* What happens if the user with the username or email already exists?
  * Due to the unique constraint, the user will be given a message explaining the username or email is already in use
* What happens if the user enters the wrong password confirmation?
  * The user will be prompted a message explaining the passwords do not match

### Acceptance Criteria
* Given that I'm a user who has not yet signed up and
  * When I'm on the `/` route
  * Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
* When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a message “User with that email or username already exists”.
* When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the homepage at the `/` route.
* Given that I am a user that just signed up
  * When I refresh the homepage at the `/` route
  * Then I will still be logged in

## Demo User

As a first-time user, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access the site without having to go through the trouble of creating a new account.

### Questions
* What will the Demo User be able to access?
  * The home page for the Demo User will include a sign up form in the top of the body.--------------------------------------------
  * The demo user will have full access to all site functionality.
### Acceptance Criteria
* Given that I am a Demo user who has yet to sign up and
  * When I’m on the `/demo` Home route-----------------------------------------------------------
  * Then there will be a home page similar to that of a logged in user.
* When the Demo user tries to interact with the site
  * Then the site will function as it would with a fully registered user.
