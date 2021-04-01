# User Stories

## All Things Users
### Register
- As an unregistered and unauthorized user, I want to be able to register for the website, Veni Vidi Voravi, via a registration form.
  - When I'm on the `/register` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the registration form.
      - So that I can start seamlessly reading and writing stories.
  - When I enter invalid data on the registration form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log-in form.
      - So that I can start seamlessly reading and writing stories.
  - When I enter invalid data on the log-in form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/register` and `/login` pages to allow me to visit the site as a guest without registering or logging in.
  - When I'm on either the `/register` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionalities (reading/writing stories and editing/deleting their own stories).

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to register / sign in page. 
    - So that I can easily log out to keep my information secure.

## All Things Stories 
### Creating Stories
- As a logged in user, I want to be able to create new stories.
  - When I'm on the `/new-story` page:
    - I can write and submit a new Story, displayed as a form with:
      - title / title image
      - author
      - body of text
        - (optional) different media files
    - So that I can share my restaurant experiences with friends.

### Reading Stories
- As a logged in user, I want to be able to view a page of trending stories (most claps).
  - When I'm on the `/stories` page:
    - I can view the trending stories on the `Home` page.
      - So that I can read and interact with the stories of other Users.

- As a logged in user, I want to be able to view a specific story and its associated comments and claps.
  - When I'm on the `/stories/:id` page:
    - I can view the content of the story, as well as the associated comments and claps.
      - So that I can read and interact with the comments and claps of other Users, and add my own comments and claps.

### Editing Stories
- As a logged in user, I want to be able to edit my own stories by clicking an "Edit" button associated with the story when viewing my story.
  - When I'm on the `/stories/:id` page:
    - I can click "Edit" to make permanent changes to the story I have posted.
      - So that I can fix any errors or update my content in my story.

### Deleting Stories
- As a logged in user, I want to be able to delete my own stories by clicking a "Delete" button associated with the story when viewing my story.
  - When I'm on the `/stories/:id` page:
    - I can click "Delete" to permanently delete a story I have posted.
      - So that if I don't believe the story should have been posted, I can easily remove it.

### Clapping on Stories
- As a logged in user, I want to be able to clap / unclap on stories by clicking a "Clap" or "Un-Clap" button associated with the story.
  - When I'm on the `/stories/:id` page:
    - I can click "Clap" to add a clap to the story.
      - So that if I really enjoyed a story I can positively affect the rating of a story.
    - I can click "Un-Clap" to add an unclap to the story.
      - So that if I disliked a story I can negatively affect the rating of a story.
    - I can click on either the "Clap" or "Un-Clap" buttons when they are already clicked to remove the respective choice on the story.
      - So that if I accidentally clicked on the button, I can easily click on the button again to remove my choice.


## All Things Comments

### Creating Comments
- As a logged in user, I want to be able to comment on a story.
  - When I'm viewing a story on the `/stories/:id` page:
    - I can view the comment submission form and comment section. 
      - So that I can comment on a story.

### Reading Comments
- As a logged in user, I want to be able to read comments on a story.
  - When I'm viewing a story on the `/stories/:id` page:
    - I can view the comment submission form and comment section.
      - So that I can read other Users' comments on a story.

### Editing Comments
- As a logged in user, I want to be able to edit my comments by clicking an `edit` button.
  - When I'm viewing a story on the `/stories/:id` page:
    - I can view the comment submission form and comment section.
      - I can click the `edit` button to make permanent changes to a comment I've posted. 
        - So that I can fix any errors or update my content in my comment.
   
### Deleting Comments
- As a logged in user, I want to be able to delete my comments by clicking a `delete` button.
  - When I'm viewing a story on the `/stories/:id` page:
    - I can view the comment submission form and comment section.
      - I can click the `delete` button to permanently remove a comment I've posted. 
        - So that when I realize I shouldn't have publicly said something, I can easily remove it.

# Follows and Feed
- As a logged in user, I want to be able to read stories, ordered by trending (most claps).
  - When I'm on the `Home` page:
    - I can see a page of trending stories, ordered by most claps.
    - I can view who has created each story, and navigate to their profile page by clicking their name.

- As a logged in user, I want to be able to read stories
- As a logged in user, I want to be able to follow a user, by clicking the follow button on their user profile page. 
- As a logged in user, other users could follow me by navigating to my profile page and clicking the follow button. 

## User Profile
- As a logged in user, I want to be able to view my profile information.
  - When I'm on the `/profile/me` page:
    - I can view my profile information (name and about section) or edit it by clicking an `edit profile` button.
    - I can view and click on any stories I have previously written.

- As a logged in user, I want to be able to view other user's profile information.
  - When I'm on the `/profile/:id` page:
    - I can view other users' profile information (name and about section) or follow them by clicking a `follow` button.
    - I can view and click on any stories they have previously written. 
