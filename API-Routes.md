## Logged in user can view All Food Trucks Page:
### Explore Food Trucks Page
* GET /api/food-trucks

## Logged in user can view My Food Trucks Page:
### My Food Trucks Page
* GET /api/my-food-trucks

## Logged in user can view a Food Truck detail page:
* GET /api/food-trucks/:foodTruckId 
### Logged in user can create a new food truck
#### Add New Food Truck button on My Food Trucks Page
#### Create Food Truck Form/Modal
* POST /api/food-trucks 
### Logged in user can edit a food truck they own
#### Edit Food Truck button on My Food Trucks Page (food truck card)
#### Edit Food Truck Form/Modal
* PUT /api/food-trucks/:foodTruckId 

### Logged in user can delete a food truck they own
#### Delete button on My Food Trucks Page (food truck card)
* DELETE /api/food-trucks/:foodTruckId 

### Logged in user can see reviews on the bottom of a Food Truck detail page:
#### Reviews Component in Food Truck detail page
* GET /api/reviews?foodTruckId=id 

### Logged in user can add a new review for a food truck if they are not the food truck owner and have not already reviewed food truck
#### Add Review button in Reviews component
#### New Review Form
* POST /api/reviews 

### Logged in user can edit a review they wrote
#### Edit Review button on user owned Review card
#### Edit Review form
* PUT /api/reviews/:reviewId 

### Logged in user can delete a review they wrote
#### Delete Review button on user owned Review card
* DELETE /api/reviews/:reviewId 
