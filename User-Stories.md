# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the homepage.
      - So that I can easily log out to keep my information secure.

## AllCourses

### Viewing Courses

- As a logged in _or_ logged out user, I want to be able to view all of the courses on the website.

  - When I'm on the `/` page:
    - I can view all courses and their ratings

- As a logged in _or_ logged out user, I want to be able to view a specific course and its associated reviews and ratings.
  - When I'm on the `/courses/:id` page:
    - I can view the content of the course, as well as the associated reviews and ratings.
      - I can view any images (up to 5) uploaded for the course in a slideshow
      - I can view the description, location, and type of course


### Add a course

- As a logged in user, I want to be able to add a new golf course to the website.
  - When I'm on the `/courses/new` page:
    - There will be a form asking for the below:
      - Course name
      - Description
      - Price
      - type
      - City
      - State
      - Latitude
      - Longitude
      - Country
      - Preview image
    - If form is filled out incorrectly I want to be validated which fields are incorrect


### Updating Course

- As a logged in user, I want to be able to update information about a course that I have posted on the website.
  - When I'm on the `/courses/:courseId/edit` page:
    - It will show a similar form to post a course but with data prefilled
    - If form is filled out incorrectly, I want to be validated which fields are incorrect

### Deleting Course

- As a logged in user, I want to be able to delete a course that I added to the website.
  - When I'm on the `/courses/:courseId/delete` page:
    - I can click "Delete" to permanently delete a course I have posted.
  - When a course is deleted, all associated reviews and photos to the course will also be deleted.

### Posting a review on Course

- As a logged in user, I want to be able to post a review on a product that I have not listed
  - When I'm on the `/courses/:courseId` page:
    - I can click "Post a review" to type a review and rate the item from 1 - 5 stars

### Editing a review on Course

- As a logged in user, I want to be able to edit a review I have posted
  - When I'm on the `/courses/:courseId` page:
    - I can click "Yes" to edit a review and rate the item from 1 - 5 stars

### Deleting a review Course

- As a logged in user, I want to be able to delete a review on a product that I posted
- When I'm on the `/courses/:courseId` page:
- I can click "delete" and be prompted to confirm I want to delete my review