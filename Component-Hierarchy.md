# Dissonance Component Hierarchy

## General 
### App
1. Log In
2. Sign Up
3. Main Server Page
4. Direct Message Page
5. Friends Page

## Session Form
* SessionFormContainer
  * SessionForm

![](https://i.imgur.com/ymorIiz.png)
![](https://i.imgur.com/6zpgzZl.png)

## Server Page / Direct Message Page / Friend's Page
* ChatFormContainer
  * ServerTextChannelShow
  * ChatForm

* Server Container
  * UsersServers
  * ServerForm
  * DirectMessages

## Server Page
* Channel Container
  * TextChannels
  * Invite User 

* ServerUsersContainer
  * ServerUserShow

![](https://i.imgur.com/kRwQtBm.png)

## Direct Message Page/ Friends Page
* UsersDirectMessagesContainer
  * DirectMessagesUsers

![](https://i.imgur.com/Z0jRBhR.png)

## Friends Page
* FriendsShowPageIndex
  * FriendForm

![](https://i.imgur.com/Bt3iWYe.png)