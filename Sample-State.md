//Sample State

myFace
  + Entities
    - Users
      + name
      + comments
      + profile
      + posts
    - Profiles
      + posts
      + comments
      + likes
    - Posts
      + comments
      + likes
    - Comments
      + likes
  + UI
  + Errors
  + Session

Friendship Join Table (Users-Users)
Likes Join Table (Users-Posts, Users-Comments)