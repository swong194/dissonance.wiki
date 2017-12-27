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
  * NewUserForm
  * SessionForm

## Server Page / Direct Message Page / Friend's Page
* Server Container
  * UsersServers
  * ServerForm
  * DirectMessages

## Server Page
* TextChannelMessages
  * ServerTextChannelShow
  * MessageForm

* Server Container
  * TextChannels
  * Invite User 

* ServerUsersContainer
  * ServerUserShow

## Direct Message Page/ Friends Page
* FriendsContainer
  * DirectMessagesList

* DirectMessagesContainer
  *MessageForm

## Friends Page
* FriendsShowPageIndex
  * FriendForm