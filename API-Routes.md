## User lands on the home page.
### Splash Page
* GET /
## Users can sign up, log in, or log in as demo user.
### Sign Up Form/Modal
* GET /signup
* POST /signup
### Log In Form/Modal
* GET /login
* POST /login

## Logged in user can view All Food Trucks Page:
### Explore Food Trucks Page
* GET /foodtrucks

## Logged in user can view My Food Trucks Page:
### My Food Trucks Page
* GET /foodtrucks

## Logged in user can view a Food Truck detail page:
* GET /foodtrucks/:foodtruckId 
### Logged in user can create a new food truck
#### Add New Food Truck button on My Food Trucks Page
#### Create Food Truck Form/Modal
* POST /foodtrucks 
### Logged in user can edit a food truck they own
#### Edit Food Truck button on My Food Trucks Page (food truck card)
#### Edit Food Truck Form/Modal
* PUT /foodtrucks/:foodtruckId 

### Logged in user can delete a food truck they own
#### Delete button on My Food Trucks Page (food truck card)
* DELETE /foodtrucks/:foodtruckId 

### Logged in user can see reviews on the bottom of a Food Truck detail page:
#### Reviews Component in Food Truck detail page
* GET /reviews 

### Logged in user can add a new review for a food truck if they are not the food truck owner and have not already reviewed food truck
#### Add Review button in Reviews component
#### New Review Form
* POST /reviews 

### Logged in user can edit a review they wrote
#### Edit Review button on user owned Review card
#### Edit Review form
* PUT /reviews/:reviewId 

### Logged in user can delete a review they wrote
#### Delete Review button on user owned Review card
* DELETE /reviews/:reviewId 
