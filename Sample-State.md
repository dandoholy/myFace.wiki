//Sample State
> {
>   entities: {
>     users: {
>       1: {
>         id: 1,
>         username: test
>         email: test@test.com
>         password_digest: XAYASMQWEQ
>         session_token: XNAMO9123SD
>       },
>       2: {
>         id: 2,
>         username: test1
>         email: test1@test.com
>         password_digest: XAYASMQWEQ
>         session_token: XNAMO91242S
>       }
>     },
>     profiles: {
>       1: {
>         id: 1,
>         user_id: 1,
>         picture_url: '/app/assets/profile_pic.png'
>       },
>       2: {
>         id: 2,
>         user_id: 2,
>         picture_url: '/app/assets/profile_pic2.png'
>       }
>     },
>     posts: {
>       1: {
>         id: 1,
>         author_id: 1,
>         title: 'Why America is Great',
>         body: 'It's the land of the free and the home of the brave.'
>         liked_by_curr_user: true
>       },
>       2: {
>         id: 2,
>         author_id: 2,
>         title: 'Why America is Terrible',
>         body: 'I have no job and I have no money and I have no freedom.'
>         liked_by_curr_user: false
>       },
>     },
>     comments: {
>       1: {
>         id: 1,
>         author_id: 1,
>         parent_id: nil,
>         post_id: 2,
>         body: 'You are clearly not a very hardworking person.  Please try harder.'
>         liked_by_curr_user: true
>       },
>       2: {
>         id: 2,
>         author_id: 2,
>         parent_id: nil,
>         post_id: 2,
>         body: 'I cannot afford the internet so I cannot argue with you.'
>         liked_by_curr_user: false
>       },
>     }
>   },
>   ui: {
>   },
>   errors: {
>   }
> }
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