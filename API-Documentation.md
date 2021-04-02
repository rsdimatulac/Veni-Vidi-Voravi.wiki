# API Routes
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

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
   - **PUT** - Updates a specific user story
      - User must own story to perform this operation, or see the edit button as an option at all
      - Uses the `stories/submit-story/` form template and auto-populates the form with the previously filled out information


### `api/users/:id/stories`
   - **GET** - Returns `5` stories
      - Includes:
         - Link to story
         - Quantity of likes
         - Comments
      - Organized by current date and then likes
### `api/follows`
   - **POST** - Creates a new follow
      - Adds targeted user to current user's followed list
      - Manifests as a button next to each username wherever they appear
### `api/likes`
   - **POST** - Creates a new "like"
      - Associated with the selected story and logged in user.
### `api/likes/:id`
   - **DELETE** - Removes the specified "like"
### `api/comments`
   - **GET** - Returns a list of comments
      - `api/comments?storyId=<storyId>` will return comments for a specific story
   - **POST** - Creates a comment
      - Comments cannot be edited or deleted, so think about what you say before you say it.
### `api/comments/:id`
   - **PUT** - Edit a comment
   - **DELETE** - Delete a comment