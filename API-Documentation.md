# API Routes
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

## Users 

### `api/users/profile/:id`
   - **PUT** - Submits a form allowing user to edit any part of their own profile

## Stories

### `api/stories/:id`
   - **PUT** - Updates a specific user story with a given id
      - User must own the story to perform this operation, or to see the edit button as an option at all
      <!-- TODO change front-end path/route -->
      - Uses the `stories/submit-story/` form template and auto-populates the form with the previously filled out information 

## Comments

### `api/stories/:id/comments`
   - **POST** - Submits a new comment to a story with a given id
### `api/stories/:id/comments/:id/`
   - **PUT** - Edits a comment with a specific id, if the user is the owner of the comment
   - **DELETE** - Deletes a comment with a specific id, if the user is the owner of the comment

## Claps

### `api/stories/:id/claps`
   - **POST** - Submits a clap to a story with a given id
   - **DELETE** - Deletes a clap with a given id
