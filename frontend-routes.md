# Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (Main Component)

The following routes, defined in `App`, will render components after `NavBar`:
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/boards`
  * `BoardIndex`
    * `BoardIndexItem`
  * `BoardForm`
* `/boards/:boardId`
  * `BoardShow`
    * `ListIndex`
      * `ListIndexItem`
        * `CardIndex`
          * `CardIndexItem`
            * `CardShow`
              * `CommentForm`
              * `CommentIndex`
        * `CardForm`
    * `ListForm`