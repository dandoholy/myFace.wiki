//Component Hierarchy
+ Root
  - App

App (always shown)
+ HeaderNavBar
  - SearchBar
  - LinkstoProfile
  - LinktoFeed
  - DropDownNotifications
  - LogOutButton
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
    + Comments
    + CommentForm
    + ReactionIcons

ProfilePage
+ SecondNavBar
  - LinkstoPages
  - ButtonLinks
  - ProfilePic
+ MainPage
  - PostForm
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