## Frontend Routes

### `/`
#### Home page
This page renders the home page regardless if a user is logged in or not.
- `GET /`
___
### `/venues`
#### Venues Home Page
If logged in, this page displays the a list of venues for the user to choose from. 
- `GET /projects`

### `/projects/:id`
#### Project page of Project {id}
This page displays the current tasks for Project {id}
- `GET /projects/:id`
- `POST /projects/:id` //deletes project, redirects to /projects

### `/tasks/:id`
#### Task page of Task {id}
This page displays the current tasks of Task {id} and associated notes
- `GET /tasks/:id`