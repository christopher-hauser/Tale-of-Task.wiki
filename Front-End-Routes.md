# User-facing routes

## ```/login```
### Log in page
This page displays a log in form.
  * ```GET /login```
  * ```POST /login```

## ```/signup```
### Sign up page
This page displays a signup form.
  * ```GET /signup```
  * ```POST /signup```

## ```/```
### Home page
This page displays a user's lists and the tasks within them, as well as a navigation bar for signing out, logging in, and viewing their profile. This is also where a user can add, edit, and delete both their tasks and lists. If a user is not logged in, it automatically directs the user to the log in page (with a link to sign up).
  * ```GET /```
  * ```GET /tasks/:taskId```

  * ```POST /tasks```
  * ```PUT /tasks/:taskId```
  * ```DELETE /tasks/:taskId```

  * ```POST /lists``` 
  * ```PUT /lists/:listId```
  * ```DELETE /lists/:listId```
  

## ```/profile```
### User profile page
This page display a users information, including their current level, experience, avatar, and personalization options.
  * ```GET /users/:userId```
  * ```PUT /users/:userId```