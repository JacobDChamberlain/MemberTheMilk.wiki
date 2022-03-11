# Frontend Routes

User-facing routes
----------------------# /login

### Log in page
This page displays a log in form

* GET /login
* POST /login

# /signup
----------------------This page displays a signup form.

### Splash page
* GET /

### /
This page displays the splash page. The login/sign-up button will take the user to login/sign-up page.

* GET /login

### /login
This page displays a form with which a user can log in raymond help.

DELETE ME
logged in user can craft a new FauxTweet, as well as a navigation bar with login/signup or logout buttons.

* POST /login

### /fauxtweets/:id
This page displays individual FauxTweets with associated FauxComments and FauxLikes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the FauxTweet, this page also displays an update and delete button. Logged in users can FauxLike the FauxTweet and FauxComments on this page, and can post FauxComments. The logged in owners of those FauxComments can update or delete them.

* GET /fauxtweets/:id
* POST /fauxtweets/:id/fauxlikes
* DELETE /fauxtweets/:id/fauxlikes
* POST /fauxtweets/:id/fauxcomments
* DELETE /fauxtweets/:id/fauxcomments

* GET /application
### /application/:id
Displays the default list, as well as lists and tasks created by the user. As well as a navigation bar with site's logo, user's icon and sign out. This page displays Edit and Trash buttons for each task. As well as a checkbox to complete the task. Logged in users also have access to creating new lists, these lists can contain user generated tasks. Clicking on a list shows the list summary which contains the number of tasks, number of tasks due, and number of tasks completed.