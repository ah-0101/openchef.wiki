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
  * The user will be redirected to the '/login' page

### Acceptance Criteria

* Given that I'm a logged-out user and
  * When I'm on the `/` route
  * Then there will be a login form with an email and password field and a "Login" button to submit the form.

## Signup

As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access the website as a normal user or as a chef.

### Questions
* What features are accessible to a user who is not logged in?
  * The user will only have access to the splash page. 
* Will the user enter a first name, last name, chef distinction and an email address to signup?
  * Yes, the user will enter all of these fields. 
* Will we confirm their password during sign up?
  * Yes, their passwords will need to match
* Where should the user be redirected after signup?
  * The user will be redirected to `/` the homepage
* What happens if the user with the email already exists?
  * Due to the unique constraint, the user will be given a message explaining the email is already in use
* What happens if the user enters the wrong password confirmation?
  * The user will be prompted a message explaining the passwords do not match

### Acceptance Criteria
* Given that I'm a user who has not yet signed up and
  * When I'm on the `/` route
  * Then there will be a signup modal with an email, first name, last name, isChef checkbox, and password field and a "Sign Up" button to submit the form.
* When I try to fill out the form with an email that already exists with a valid password and press Enter or press the "Sign Up" button
  * Then at the top of the form, I will see a message “User with that email already exists”.
* When I try to fill out the form with a valid email, first name, last name, isChef checkbox, and password and press Enter or press the "Sign Up" button
  * Then I will be redirected to the dashboard at the `/` route.
* Given that I am a user that just signed up
  * When I refresh the dashboard at the `/` route
  * Then I will still be logged in

## Demo User

As a first-time user, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access the site as a user without having to go through the trouble of creating a new account.

### Questions
* What will the Demo User be able to access?
  * The slash page for the Demo User will include a sign up form in the top of the body.
  * The demo user will have full access to all site functionality.
### Acceptance Criteria
* Given that I am a Demo user who has yet to sign up and
  * When I’m on the `/dashboard` Home route
  * Then there will be a home page similar to that of a logged in user.
* When the Demo user tries to interact with the site
  * Then the site will function as it would with a fully registered user.

## Search Bar

As a logged-in user, I want to be able to use a search bar to search for chefs by name or cuisine type so that I can find chefs to my liking.

### Questions
* Where will the search bar be displayed?
  *The search bar will be displayed in the center of the Navigation Bar at the top of the page
* How will the search results be displayed?
  * User search results will be displayed as they are typing their result.
  * Once a user hits enter, the top results of their search will show up on the same page
* What will be displayed in the Search Bar? 
  * The User will have to choose the date, the time, and the duration of the time they want the chef 
    for
### Acceptance Criteria
* Given that I am a logged-in user
  * When I want to search to book a chef for a particular date, time, and duration
    * Then I will be presented with chefs that are available at that time
  * When I want to search for a chef that can cook a particular food type
    * Then I will be presented with all of the chefs that can cook that particular food type
  * When I want to make a new search
    * Then the new search results will be populated on the same page 

## Reservations
As a logged-in user, I want to be able to create, edit, delete, and view all of the reservations that I have made.

### Questions
* What information is needed to be able to create a reservation for a chef?
  * Date, time, duration, Chef ID, User ID, and Location is needed for the reservation
* How will the user be able to create the reservation?
  * On a Chef's profile page, users will be able to click on a button that will present the user 
    with a form where they are able to book a reservation for a chef.
* Where will the user be able to see their reservations?
  * Users will be able to view all of their reservations on their profile page
### Acceptance Criteria 
* Given that I am a logged in user,
  * When I click on the button to book a chef
    * Then I will be presented with a form to fill out the information needed to book a reservation
  * When I go to my profile page
    * Then I am able to see a list of my current and past chef reservations

## CRUD Ratings and Reviews

As a logged in user I want to be able to leave a written rating and a star review for a Chef that I've hired.

### Questions

- Will I be able to edit/delete my review?
  - Yes, the user can edit and remove their own reviews and ratings.
- Will I be able to leave reviews and ratings for Chefs that I have booked but who have not yet cooked for me, or Chefs whom I have not yet hired?
  - No, the user will only be able to review and rate Chefs after the date of hiring has passed.

### Acceptance Criteria

- When I try to leave a review for a Chef whom I have not yet hired,
  - Then I will not have access to review or rate that Chef.
- When I try to leave a review for a Chef whom I have hired, but whose hire date has not yet passed,
  - Then I will not have access to review or rate that Chef.
- When I try to leave a review for a Chef who has cooked for me,
  - Then I can create, edit, and delete my review at any time.

## Favorites

As a registered user, I want to be able to add Chefs to my favorites list.

### Question

- Can I add a Chef to my favorites who has not cooked for me.
  - Yes, a user can add any Chef to their favorite's list.
- Can I unfavorite a Chef from my favorite's list?
  - Yes.
- Where will I be able to view my favorite Chef's list?
  - The user can view their favorite's list on their profile page.

### Acceptance Criteria

- When I am on a Chef's profile page,
  - Then I can click the "favorite" button/icon to add the Chef to my favorite's list.
- When I am on my profile page,
  - Then I can click the "remove" button to remove the Chef from my favorite's list.

## Chef Profile
As a logged in chef, I want to be able to see all of my reservations, edit my Chef Profile Page, and view my reviews.

### Questions
- What content will a chef be able to edit on their profile page?
    - The chef will be able to edit their food types, price, and bio
- Where will a chef be able to view all of their reservations?
    - The chef will be able to view all of their reservations on their dashboard
## Acceptance Criteria
- When I am on my profile page and want to edit my information
  - Then I will be presented with a form to edit my current information
- When I want to see all of my reservations
  - Then I will be able to view all of the reservations on my dashboard 




