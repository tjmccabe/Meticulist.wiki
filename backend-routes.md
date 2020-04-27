# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users/` - user signup
* `GET /api/users/:id` - fetch user info
* `PATCH /api/users/:id` - edit user info

### `session`

* `POST /api/session/` - existing user login
* `DELETE /api/session` - logout

### `boards`

* `GET /api/boards/` - fetch all boards that current_user may access
* `POST /api/boards/` - create board
* `GET /api/boards/:id` - fetch board along with associated lists, cards, & admin/member info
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

* `GET /api/cards/:card_id/comments` - fetch all comments of a card
* `POST /api/comments` - create comment
* `PATCH /api/comments/:id` - edit comment
* `DELETE /api/comments/:id` - delete comment

### `board_memberships`

* `POST /api/board_memberships/` - create board membership (share board)
* `DELETE /api/board_memberships/:id` - delete board membership (unshare board)