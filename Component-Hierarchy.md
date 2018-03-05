//Component Hierarchy
+ Root
  - App
    + HeaderNavBar
    + Main Content
       - Feed (/) **OR**
       - Profile (/u/:user_id)
    + Friends Side Bar

Session
+ SessionForm, LoginFormContainer
  - Route: / while logged out
  - state: errors.login
+ SessionForm, CreateUserFormContainer
  - Route: / while logged out
  - state: errors.signup

App (always shown)
+ HeaderNavBar
  - SearchBar
    + UserSearchIndexContainer & UserSearchIndex
      - UserSearchItem
    + state: ui
  - LinkstoProfile
  - LinktoFeed
  - DropDownNotifications
  - LogOutButton
     + state: session
+ FriendsSideBar
  - ContactPages
  - ContactList
    + ClicktoOpenChat
    + SearchFriends

FeedPage
+ GroupsSideBar
   - NewsBox
   - GroupsBox
   - GamesBox
   - Ads
+ MainSection
  - Feed
    + PostIndexContainer & PostIndex
      - Route: /#/
      - state: posts, users
      - PostItem
        + CommentFormContainer, CommentForm, CommentIndexContainer, CommentIndex, CommentItem
          - state: comments, users, ui
    + Comments
    + CommentForm
    + ReactionIcons

ProfilePage
+ SecondNavBar
  - LinkstoPages
  - ButtonLinks
  - ProfilePic
+ MainPage
  - Route: /#/u/:user_id
  - PostFormContainer, PostForm
    + state: ui
  - PostIndexContainer (wall posts), PostIndex, PostItem
    + state: posts[:id], users
    + TabstoSelect
    + CommentList
    + CommentForm
    + Icons
  - PersonalFeed
    + Comments
    + CommentForm
    + ReactionIcons
+ InfoSideBar
  - SearchBarforProfile
  - PhotoSection
  - FriendsSection
  - NavBartoMisc(Privacy, Terms, etc)