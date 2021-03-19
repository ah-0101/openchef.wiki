# /api/

### /chef
// Query users table to populate profile page
* `/chef/:chef_id`
  - includes: chef, food-types, reservations

### /profile
* A logged in chef will be able to view all of their current and past reservations:
  * Query Reservations table
    * chef_id === user.id (logged in user's id)

### /reservations


### /favorites

### /users

### /reviews


### /search
// Query Users table upon first render
  // include Chefs table
  // through Chefs include food-type

This query will generate a list of all chefs and all food-types into a variable which is sent to the Redux store