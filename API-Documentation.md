# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
  * A logged in user can create a new task and add it to a list without causing a refresh/redirect.
    * ``` POST /tasks/```

  * A logged in user can remove or update a task from a list of tasks without causing a refresh/redirect.
    * ``` DELETE /tasks/:taskId ```
    * ``` PUT /tasks/:taskId ```

  * A logged in user can view the information on a specific task within a list without causing a refresh/redirect.
    * ``` GET /tasks/:taskId ```


## Lists
   *  A logged in user can create a new list to add tasks to without causing a refresh/redirect.
     * ``` POST /lists/```

  *  A logged in user can remove or edit a list without causing a refresh/redirect.
     * ``` DELETE /lists/:listId```
     * ``` PUT /lists/:listId```

  * A logged in user can view all of the tasks within a list without causing a refresh/redirect.
     * ``` GET /lists/:listId/tasks/```

## Users
  * A logged in user can view their information, either on the homepage or their profile page.
     * ``` GET /users/:id/```


