# HTML
* `GET/ StaticPagesController#root`

# Users
* `POST /api/users` -Sign Up
* `GET /api/users/id` -Get user
* `PATCH /api/users/id/edit` -edit user

# Sessions
* `POST /api/session` -Login
* `DELETE /api/session` -Logout

# Videos
* `GET /api/videos` - Videos Index
* `GET /api/videos/:id` - Video Show page
* `POST /api/videos` - Upload Video
* `PATCH /api/videos/:id` - Edit Video
* `DELETE /api/videos/:id` - Remove Video

# Comments
* `POST /api/video/:video_id/comments` - Post comment
* `DELETE /api/comments/:id` - Delete comment

