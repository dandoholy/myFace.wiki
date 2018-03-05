//Routes

Back-end Routes
  + 'GET /api/user' user_info
  + 'GET/UPDATE /api/user/:user_id/profile/:profile_id' user_profile_show
  + 'GET/POST/UPDATE /api/post/:post_id' post_show
  + 'GET /api/post/:post_id/comments' post_comments_index
    - 'POST/UPDATE /api/post/:post_id/comments' comment and nested comment form
  + 'GET /api/comment/:comment_id' comment_show
    - 'POST/UPDATE /api/comment/:comment_id' additional comment and nested comment form

Front-end Routes
  + '/' user feed page
  + '/u/:user_id' profile
  + '/signup' signup page
  + '/login' login page