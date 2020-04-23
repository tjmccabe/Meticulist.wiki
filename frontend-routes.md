# Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (Main Component)

The following routes, defined in `App`, will render components after `NavBar`:
* `/`
  * `Splash`
  * Redirect to `/boards` if logged in
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/boards`
  * `BoardIndex`

...to be continued