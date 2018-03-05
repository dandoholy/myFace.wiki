//Component Hierarchy
+ Root
  - App
    + HeaderNavBar
    + Main Content
       - Feed (/) **OR**
       - Profile (/u/:user_id)
    + Friends Side Bar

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