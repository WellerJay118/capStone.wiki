# Projects
## Create new Project
   * As a logged in user, I want to be able to create a new Project with a button
     * When logged in on the home page, I can click the `+ Project` button, add a project name and project description, click create button to save.
## View my project
   * As a logged in user, I want to be able to view all my current and past projects on my profile page
     * When I am on the `/users/:id` page:
       * I can view current and past projects
         * I can edit, complete, or delete those projects
## Edit a project
   * As a logged in user and owner of the project, I want to be able to edit a project description and name with a button
     * When I am on the `user/:id` page:
       * I can click an edit button to make changes to the project name and description
       * I can click a complete button to mark `complete` the project
## Delete a project
   * As a logged in user and owner of a project, I want to be able to delete a project
     * When I am on the `/users/:id` page or `/projects/:id`
       * I can click a delete button to delete a project

# Tasks
## Create new task
   * As a logged in user, I want to be able to create a new task with a button and assign it to a person
     * When logged in on the `/projects/:id` page, I can click the add task button, add a task name and task description, click create button to save.
## View my tasks
   * As a logged in user, I want to be able to view all my current and past tasks on my profile page or project page
     * When I am on the `/users/:id` or `/projects/:id` page:
       * I can view current and past tasks
         * I can edit, complete, or delete those tasks
## Edit a task
   * As a logged in user and the task is assigned to me or I am the project owner, I want to be able to edit a task description and name with a button
     * When I am on the `/projects/:id` page:
       * I can click an edit button to make changes to the task name and description
       * I can click a complete button to mark `complete` the task
## Delete a task
   * As a logged in user and owner of a project, I want to be able to delete a task
     * When I am on the `/projects/:id`
       * I can click a delete button to delete a task


# User Profile
## View my tasks and projects
   * As a logged in user, I want to be able to view all my current and past tasks/projects on my profile page
     * When I am on the `/users/:id` page:
       * I can view current and past tasks
     * When I am on the `/users/:id/edit` page:
       * I can view my current information (email/password)
## Edit user information
   * As a logged in user, I want to be able to edit my email and password.
     * When I am on the `/users/:id` page"
       * I can click a button to view and edit my information (email/password)

# Teams
## Create a team
   * As a logged in user and project owner, I want to be able to create a team for that project on the project page.
   * When I am on the `/projects/:id` page:
     * I can click an add team button and be able to give that team a name and add users to it
## View Team
   * As a logged in user and member/owner of a team, I want to be able to see the team members
     * When I am on the `/users/:id` or `/projects/:id` page
       * I want to see a button for the team name that will show me it's members
## Edit Team Members
   * As a logged in user and project owner, I want to be able to edit the list of team members. I am automatically a member.
     * When I am on the `/projects/:id` page:
       * I want to click a button to edit the members of the team(add/remove members)
