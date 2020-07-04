# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users/` - user signup
* `DELETE /api/users/:id` - delete user

### `session`

* `POST /api/session/` - existing user login
* `DELETE /api/session` - logout

### `boards`

* `GET /api/boards/` - fetch list of all boards that current_user may access
* `POST /api/boards/` - create board
* `GET /api/boards/:id` - fetch board along with associated lists, cards, comments, & admin/member info
* `PATCH /api/boards/:id` - edit board
* `DELETE /api/boards/:id` - delete board

### `lists`

* `POST /api/lists` - create list
* `PATCH /api/lists/:id` - edit list
* `DELETE /api/lists/:id` - delete list

### `cards`

* `POST /api/cards` - create card
* `PATCH /api/cards/:id` - edit card
* `DELETE /api/cards/:id` - delete card

### `comments`

* `POST /api/comments` - create comment
* `PATCH /api/comments/:id` - edit comment
* `DELETE /api/comments/:id` - delete comment

### `board_memberships`

* `POST /api/board_memberships/` - create board membership (share board)
* `DELETE /api/board_memberships/:id` - delete board membership (unshare board)