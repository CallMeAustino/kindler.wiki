## Frontend Routes

* Root
    * App
         * NavBar
         * Main (component)
         * Footer

The following routes defined in `Main`, will render components between `NavBar` and `Footer`.
* `/`
   * `Splash` (This will contain an assortment of misc. projects, determining factor on which appear currently unclear)
* `/login?ref=nav` **(emulated from kickstarter site, what is ref=nav?)**
   * `SessionForm`
* '/signup`
   * `SessionForm`
* `/category?` 
   * `Category` (Will I need a component for each category?)
* `/category/user/:projectName/name`
   * `ProjectComponent`
* `/category/user/:projectName/edit`
   * `ProjectForm`

QUESTIONS: 
1. The User pages don't seem to modify the URL, but open a modal that hovers over the project you navigated from. Unsure how to implement this.
