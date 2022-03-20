## Login/Logout

### Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

_**Acceptance Criteria**_

- [ ] There should be a page that shows the sign up form.
- [ ] The form should have a fields for email, username, first name, last name, password, and confirm password,.
- [ ] When the sign up button is clicked the user should be redirected to splash page.

### Login

* As an unauthorized user, I want to be able to log into my account, so that I can access the site's functionality specific to my account.

_**Acceptance Criteria**_

- [ ] There should be a modal pop up that shows the login form.
- [ ] The form modal should have fields for email and password.
- [ ] When the login button is clicked the modal should close and the user should be redirected to splash page.

### Demo user

* As an unregistered user and unauthorized user, I would like to be able to log in as a demo user, so that I can explore the site's functionality without signing up.

_**Acceptance Criteria**_

- [ ] A demo user login button is clearly visible on the navbar, login modal, and sign up page.

## Food Trucks

* As a logged out user, I want to be able to view a preview of the site on the splash page.

_**Acceptance Criteria**_

- [ ] The splash page renders a picture of a food truck along with a brief text description enticing the user to explore the food trucks listed on the site.
- [ ] A user must log in to see any details or additional functionality of the site.

* As a signed in user, I want to be able to create, read, edit, and delete food truck pages.

_**Acceptance Criteria**_

- [ ] A logged in user can view a list of all food trucks featured on the site and interact with each of them to view the food truck detail page.
- [ ] Each user has a my food trucks page that shows all food trucks they own.  
- [ ] The create food truck button on the my food trucks page opens a modal to create a new food truck page.
- [ ] Each food truck has a detail page with all details about the food truck. 
- [ ] The food truck detail page has an edit food truck button if the current user owns that food truck.
- [ ] The edit food truck button opens a modal (pre-populated with the current details) for an owner to be able to edit the page details.
- [ ] The food truck detail page has a delete food truck button if the current user owns that food truck.
- [ ] The delete food truck button deletes the food truck from the site and redirects the user to the my food trucks page.


## Reviews

* As a signed in user, I want to be able to view, create, edit, and delete reviews for food trucks.

_**Acceptance Criteria**_

- [ ] All reviews/ratings for a food truck will show on a food truck detail page.
- [ ] If a user does not own the food truck, they can click the add review button.
- [ ] The add review button opens a review form with fields for selecting a rating and text content.
- [ ] Once a review is submitted, if the user owns the review, it will show an edit review button and a delete review button.
- [ ] The edit review button opens a modal with pre-populated fields for the user to edit.
- [ ] The delete review button will remove the review from the list of the reviews.
- [ ] The food truck detail page shows the total number of reviews, as well as the average rating.




