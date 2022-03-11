# Frontend Routes

User-facing routes

### Splash page








# /
This page displays the splash page. The login/sign-up button will take the user to login/sign-up page.

* GET /login
* GET /signUp

### /login
This page displays a form in which a user can log in.

### /signUp
This page displays a form in which a user can sign up.





# /login

* POST /application/login

Allows users to login, if they don't have an account can redirect to sign up page.





# /signUp

* POST /application/users

Allows users to sign up, if they already have an account can redirect to login up page.




# /task
* GET /application/tasks
* POST /application/tasks

### /tasks/:id
Displays tasks created by the user. This page displays Edit and Trash buttons for each task. As well as a checkbox to complete the task. Users are able to use the search bar to search for tasks.











# /list

* POST /lists
### /application/list
Logged in users have access to creating new lists, these lists can contain user generated tasks. Clicking on a list shows the list summary which contains the number of tasks, number of tasks due, and number of tasks completed.