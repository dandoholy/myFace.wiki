//DB Schema

Users
  + id
  + username
  + email
  + password
  + session_token

Profile
  + id
  + user_id
  + pic
  + url

Posts
  + id
  + author_id
  + title
  + body
  + ~~liked_by_curr_user~~
  + privacy (1: public, 2: friends only, 3: private)

Comments
  + id
  + author_id
  + parent_id (comment)
  + post_id
  + body
  + ~~liked_by_curr_user~~

Friends (JOIN)
  + requester_id
  + requested_id

~~Feed (JOIN)~~
  + ~~profile_id~~
  + ~~post_id~~

~~PostLikes (JOIN)~~
  + ~~post_id~~
  + ~~user_id~~

~~Comment Likes (JOIN)~~
  + ~~comment_id~~
  + ~~user_id~~

Likes (JOIN)
  + user_id
  + liked_id
  + liked_type (post vs. comment)