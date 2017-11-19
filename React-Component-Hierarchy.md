
## 1) Main page

### Navbar
SessionButtonsContainer + SessionButtons
 - State: session -> FrontPage
EmailFormContainer + EmailForm
 - State: session - email

### Footer 


## 2) Session

### Navbar
SessionButtonsContainer + SessionButtons
 - State: session
SessionFormContainer + EmailForm
 - Route: /#/sign_up and /#/sign
 - State: errors.session

### Footer 

## 3) Workspace

### SidebarContainer
CurrentUserContainer + CurrentUser
 - State: session - currentUser
    -> ChannelIndexContainer + ChannelIndex
 - State: channels
 - ChannelIndexItem

   + State: channels[:id]


## 4) Channel Sidebar

### ChannelSidebar

 - ChannelShowContainer + ChannelShow

   + State: channels
UserIndex


## 5) DM New

### DMForm and DMFormContainer
 - Extra: UserSearch
 - UserIndex


### 6) Message Thread

 - MessageThread + container
   + MessageIndex
