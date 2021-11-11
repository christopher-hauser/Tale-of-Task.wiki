# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
  * A logged in user can remove or update a task from a list of tasks without causing a refresh/redirect.
    * ``` DELETE /tasks/:taskId ```
    * ``` PUT /tasks/:taskId ```

  * A logged in user can create a new task and add it to a list without causing a refresh/redirect.
    * ``` POST /tasks/```

  * A logged in user can view the information on a specific task within a list without causing a refresh/redirect.
    * ``` GET /tasks/:taskId ```


## Lists
  



