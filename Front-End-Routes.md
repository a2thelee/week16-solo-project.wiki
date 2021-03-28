## Frontend Routes

### `/`
#### Home page
This page redirects to the "/projects" page if a user is logged in, or redirects to login or signup page
- `GET /`
___
### `USERS`
### `/user/login`
#### Log in page
This page displays a log in form
- `GET /login`
- `POST /login`

### `/user/logout`
#### Logout button
This button redirects to / and logs the user out
- `POST /logout`

### `/user`
#### Sign up page
This page displays a sign up form
- `GET /`
- `POST /`
___

### `/projects`
#### Project Home Page
This page displays the home page whether a user is logged in or not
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