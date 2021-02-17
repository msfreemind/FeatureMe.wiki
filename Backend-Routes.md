# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users - returns the user information of displayed videos and for the User Search feature`
* `POST /api/users - sign up`

### `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`

### `videos`
* `GET /api/videos - returns relevant videos (filtered by data/params)`
* `GET /api/videos/:id - returns video`
* `POST /api/videos - creates a video`
* `PATCH /api/videos/:id - edit a video`
* `DELETE /api/videos/:id - remove a video`

### `reactions`
* `POST /api/reactions - like/dislike a video`
* `DELETE /api/reactions/:id - remove like/dislike from video`

### `comments`
* `POST /api/comments - comment on a video`
* `DELETE /api/comments/:id - remove comment from video`

Note: reactions and comments do not include a GET route because we will have these routes render the api/videos/show.json.jbuilder view.