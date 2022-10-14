# Users

## Signup

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the /signup page:
        - I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass.
            - So that I can try to signup again.

## Login

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the /login page:
        - I would like to be able to enter my username or email and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the lob-up form.
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the log-up form:
        - I would like the website to inform me of the validations I failed to pass.
            - So that I can try to login again.

## Logout

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to the home page.
            - So that I can easily log out to keep my information secure.

## Login as Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the /login page to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either the /login page:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - So that I can test the site's features and functionality without needing to stop and enter credentials.

# Tasks

## Viewing Existing Tasks
 
* As a logged in user I want to easily see all of my tasks.
  * When on the `/app` page:
    * I will see all of my tasks listed in the center of the screen
      * So that I can easily determine what I need to do. 

## Create New Task

* As a logged in user I want to be able to create a new task.
  * When on the `/app/all` page:
    * I will see a `Create a task` button that adds a new task to the list
      * So that I can populate my to-do list.

## Edit Existing Task

* As a logged in user with a task selected, I want to see the task details displayed to the right with a visible button to save any changes.
  * When on the `/app/:taskId` page:
    * I want to see the details displayed to the right with each of the details clickable
    * So that I can update the details of my task

## Delete Task

* As a logged in user, I want to be able to delete tasks.
  * When on the `/app/:taskId` page:
    * I want to see a button in the toolbar that lets me delete the selected task
    * So that I can remove tasks without completing them.

# Lists

## View Lists
* As a logged in user, I want to be able to see all of my lists.
  * When on the `/app` page:
    * I want to see my lists displayed on a banner to the left
      * So that I can see how my tasks are grouped/organized.

## Create New List
* As a logged in user, I want to be able to easily create a new list.
  * When on the `/app` page:
    * I want to see a plus button next to my lists that lets me add a new list
      * So that I can easily organize my tasks.

## Edit Existing Lists
* As a logged in user, I want to be able to rename my list.
  * When on the `/app` page:
    * I want a button to appear next to the list that lets me rename my list
      * So that I can change the name of my list.

## Delete Existing Lists
* As a logged in user, I want to be able to delete my lists.
  * When on the `/app` page:
    * I want a button to appear next to the list that lets me delete my list
      * So that I can remove lists that I no longer need.

# Tags
## Create Tag
* As a logged in user, I want to be able to create tags for my tasks
  * when on the `/app` page:
    * I want to be able to add tags that can be used on tasks

## Delete Tag
  * As a logged in user, I want to be able to delete tags
    * when on the `/app` page:
      * I want to see a small button on the tag that deletes it

## View Tags
  * As a logged in user, I want to see the tags I have created 
    * when on the `/app` page: 
       * I want to see the tags I have created listed in the sidebar
 
# Search
## Create Search
  * As a logged in user, I want to be able to search for tasks using a search bar
    * when on the `/app` page:
      * I want to see a search bar at the top that allows me to search tasks by name