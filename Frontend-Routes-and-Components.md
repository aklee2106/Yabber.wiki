# Frontend Routes
Our components are organized as follows: 
* `Root`
  * `App`
    * `NavBar`
    * `SideBar`
    * (main component goes here)  

The following routes, defined in `App` will render components in the main component. 
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:network_id`
  * `FeedComponent`
* `/users/:user_id`
  * `ProfileComponent`
  * `PostIndexItem`
* ``/users/:user_id`
  * Edit user profile page
* `/groups/conversations/new`
* `/groups/conversations/:conversation_id/edit`
* `/groups/new`







