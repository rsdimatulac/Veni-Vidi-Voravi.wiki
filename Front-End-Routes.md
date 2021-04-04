# Front-End Routes

## Landing Page

### `/welcome`
   - **GET** - Returns the landing page

### `/our-story`
   - **GET** - Returns a page with the developers' stories

## Home Page

### `/`
   - **GET** - Returns a page with a feed of trending stories

## Users

### `users/register`
   - **GET** - Returns a page with a form to register
   - **POST** - Submits a form with a first name, last name, email and password

### `users/login`
   - **GET** - Returns a page with a form to login
   - **POST** - Submits a form with email and password

### `users/:id`
   - **GET** - Returns a user profile page populated with full name, biography, and 5 most recent stories, and following status
   - **PUT** - Submits a form allowing user to edit any part of their own profile

## Stories

### `stories/create`
   - **GET** - Returns a form to create a story
   - **POST** - Submits story via a form
### `stories/:id`
   - **GET** - Returns the story with the given id
   - **DELETE** - Deletes the user story with the given id 
      - User must own story to perform this operation, or see the delete button as an option at all
   - **PUT** - Updates a specific user story with a given id
      - User must own the story to perform this operation, or to see the edit button as an option at all
