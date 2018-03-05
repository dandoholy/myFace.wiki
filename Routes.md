//Routes

Back-end Routes
  + 'GET/POST /api/user' - user_info and sign-up
  + 'POST/DELETE /api/session' - log-in and log-out
  + 'GET/UPDATE /api/user/:user_id/profile/:profile_id' - user_profile_show
  + 'GET /api/posts/' - fetches relevant posts (filtered by data/params)
  + 'POST/UPDATE /api/posts/:post_id' - post_show
  + 'GET /api/posts/:post_id/comments' - post_comments_index
    - 'POST/UPDATE /api/posts/:post_id/comments' - comment and nested comment 
  + 'GET /api/comment/:comment_id' - comment_show
    - 'POST/UPDATE /api/comment/:comment_id' - additional comment and nested comment form
  + 'POST/DELETE /api/posts/:post_id/likes' - like/unlike a post
  + 'POST/DELETE /api/posts/:post_id/comments/likes' - like/unlike a comment

Front-end Routes
  + '/'
    - when logged in: user feed page
    - when logged out: sign-up and login
  + '/#/u/:user_id' - profile
    - limited info when not-friended (privacy settings?)
  + '/#/u/:user_id/edit' - edit profile
-----
  + '/#/p/new' - new post
  + '/#/p/:post_id/edit' - edit post
  + '/#/p/:post_id/c/new' - new comment  (perhaps nested under p/:post_id?)
  + '/#/p/:post_id/c/edit' - edit comment (perhaps nested under p/:post_id?)
-----