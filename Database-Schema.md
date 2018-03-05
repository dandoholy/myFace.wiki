//DB Schema

Users
  + id | integer | not null, primary key
  + username | string | not null, indexed, unique
  + email | string | not null, indexed, unique
  + password | string | not null
  + session_token | string | not null, unique

Profile
  + id | integer | not null, primary key
  + user_id | integer | not null, indexed, foreign key
  + pic | string | not null
  + url | string | not null

Posts
  + id | integer | not null, primary key
  + author_id | integer | not null, indexed, foreign key
  + body | text | not null
  + privacy (1: public, 2: friends only, 3: private) | integer | default: 1
  + ~~title~~
  + ~~liked_by_curr_user~~

Comments
  + id | integer | not null
  + author_id | integer | not null, indexed, foreign key
  + parent_id (comment) | integer, foreign key
  + post_id | integer | not null, indexed, foreign key
  + body | text | not null
  + ~~liked_by_curr_user~~

Friends (JOIN)
  + requester_id | integer | not null, foreign key
  + requested_id| integer | not null, foreign key

Likes (JOIN)
  + id | integer | not null, primary key
  + user_id | integer | not null, foreign key
  + liked_id | integer | not null, foreign key
  + liked_type (post vs. comment) | string | not null

~~Feed (JOIN)~~
  + ~~profile_id~~
  + ~~post_id~~

~~PostLikes (JOIN)~~
  + ~~post_id~~
  + ~~user_id~~

~~Comment Likes (JOIN)~~
  + ~~comment_id~~
  + ~~user_id~~

