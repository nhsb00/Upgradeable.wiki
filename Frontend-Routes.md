## Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
      * `NavBar`
         * `search bar`
         * `login/signup`
      * (main component)
      * `Footer`

The following routes in App will render between the `NavBar` and the `Footer`. 
* `/`
   * `Home`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/users/:id`
   * `Projects`
   * `CreateProject`
   * `EditProject`
* `/categories`
   * `CategoriesIndex`
* `/projects`
   * `ProjectsIndex`
      * `ProjectsIndexItem`
* `/projects/create`
   * `ProjectCreateForm`
      * `Add Title`
         * `Add image or video, and description`
         * `Add Step include image, body`
* `/projects/:id`
   * `ProjectShow`
      * `StepsIndex`
         * `StepsIndexItems`
   * `CommentsIndex`
      * `CommentsIndexItems`
   * `CommentsCreateForm`
   * `CommentsEditForm`
   * `CommentsDelete`
* `/projects/:id/edit`
   * `ProjectsEditForm`
   * `StepsEditForm`
   * `StepsDelete`
* `/projects/:id/steps/:id/edit`
   * `AddStepTitle`
   * `AddImage`
   * `AddStepBody`
* `/projects/search`
   * `ProjectsIndex`
      * `ProjectsIndexItem`

