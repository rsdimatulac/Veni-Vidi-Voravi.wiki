# API Routes
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

## Users 
- A unregistered user may:

### `api/users/`
   - **POST** - Submits a form with a first name, last name, email and password

- A registered user may:

### `api/users/login`
   - **POST** - Submits a form with email and password
### `api/users/profile/:id`
   - **GET** - Returns a user profile page populated with full name, biography, and 5 most recent stories, and following status
   - **PUT** - Submits a form allowing user to edit any part of their own profile

## Stories
- A logged in user may:

### `api/stories/`
   - **GET** - Return a list of the trending stories
   - **POST** - Submits story via a form
   - Story will then populate the feed
### `api/stories/:id`
   - **GET** - Returns the story with the given id
   - **DELETE** - Deletes the user story with the given id 
      - User must own story to perform this operation, or see the delete button as an option at all
   - **PUT** - Updates a specific user story with a given id
      - User must own the story to perform this operation, or to see the edit button as an option at all
      <!-- TODO change front-end path/route -->
      - Uses the `stories/submit-story/` form template and auto-populates the form with the previously filled out information 
### `api/users/:id/stories`
   - **GET** - Returns five most recent stories posted by a user
      - Includes:
         - Link to story
         - Quantity of claps
         - Comments
      - Organized by most recent


## Comments
- A logged in user may:

### `api/stories/:id/comments`
   - **GET** - Returns a list of comments associated with a specific story id
   - **POST** - Submits a new comment to a story with a given id
### `api/stories/:id/comments/:id/
   - **PUT** - Edits a comment with a specific id, if the user is the owner of the comment
   - **DELETE** - Deletes a comment with a specific id, if the user is the owner of the comment

## Claps
- A logged in user may: 

### `api/stories/:id/claps
   - **GET** - Returns the number of claps associated with a specific story id
   - **POST** - Submits a clap to a story with a given id
   - ??? PUT/DELETE for removing a clap ???
