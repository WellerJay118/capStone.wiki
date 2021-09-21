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