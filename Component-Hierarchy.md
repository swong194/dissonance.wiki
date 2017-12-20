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

![](https://wireframe.cc/pro/pp/69257222b132786)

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

## Direct Message Page/ Friends Page
* UsersDirectMessagesContainer
  * DirectMessagesUsers

## Friends Page
* FriendsShowPageIndex
  * FriendForm