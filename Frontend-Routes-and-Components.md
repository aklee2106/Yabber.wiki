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
  *  REDIRECT to `login.microsoftonline.com`
* `/signup`
  * `SessionForm`
* `/:network_id`
  * `FeedComponent`
* `/users/:user_id`
  * `ProfileComponent`
  * `PostIndexItem`
* `/groups/conversations/new`
  * PostForm
* `/groups/conversations/:conversation_id/edit`
  * PostForm
* `/groups/new`
  * GroupForm







