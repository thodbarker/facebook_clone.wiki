My components are:

* `Root`
    * `App`
       * `NavBar`
       * Main content 
       * Messaging always appears to the right
       * `Footer`

These routes will be defined in App. They will render all the components between the NavBar and Footer:

`/`
   * Redirects to SessionForm or Index

`/login`
   * SessionForm

`/signup`
   * SessionForm

`/feed`
   * NewPost
   * PostIndex
      * Post

`/users/:username`
   * Profile
   * NewPost
   * PostIndex
      * Post