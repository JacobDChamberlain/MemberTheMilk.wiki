# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Tasks
* A logged in user may delete one of their own Tasks, removing it from the list of visible Tasks without causing a refresh/redirect.

    * POST /api/tasks
    * DELETE /api/tasks/:id
## isComplete
* A logged in user can complete a Task with visible confirmation without causing a refresh/redirect.

    * POST /api/tasks/:id/complete
    * DELETE /api/tasks/:id

## Lists
* A logged in user may create, rename, or delete their created lists.

    * POST /api/lists/:name
    * PATCH /api/lists/:name
    * DELETE /api/lists/:name