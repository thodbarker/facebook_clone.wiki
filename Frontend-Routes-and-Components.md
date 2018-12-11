### My main components are:

* `Root`
    * `App`
       * `NavBar`
       * Main content 
       * Messaging always appears to the right
       * `Footer`

### The following routes will be defined in App. They will render all the components between the NavBar and Footer:

`/`
   * Redirects to `SessionForm` or `Index`

If a user is signed in, `/` will redirect them to the `newsfeed` page. Otherwise it will redirect them to the `/loggedOut` page.

---

`/loggedOut`
   * `CreateUserForm` will create a new user (ie. signup)
   * `LoginUserForm` will log in a user (sign in)

The logged out page will render two components, a login for existing users, and a sign up for new users.

---

`/newsFeed`
   * `NewPost`
   * `PostIndex`
      * `Post`

The `newsFeed` will have a component at the top allowing users to post. These posts will display on the newsfeed but will also be added to the users `Profile` page. Under the `NewPost` form there will be an index displaying all the posts. Each of those will be a `Post` component.

---

`/users/:id`
   * `Profile`
   * `NewPost`
   * `PostIndex`
      * `Post`

The `/users/:id` page will be an individual users profile page. It will render a `Profile` component which will hold data about the user. It will also render the `NewPost` component and a `PostIndex` of posts from that specific user. 