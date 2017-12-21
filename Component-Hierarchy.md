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

![](https://i.imgur.com/UIBfZur.png)
![](https://i.imgur.com/tHWB1no.png)

## Server Page / Direct Message Page / Friend's Page
* ChatFormContainer
  * ServerTextChannelShow
  * ChatForm

* Server Container
  * UsersServers
  * ServerForm
  * DirectMessages

![](https://i.imgur.com/YajGRPQ.png)

## Server Page
* Channel Container
  * TextChannels
  * Invite User 

* ServerUsersContainer
  * ServerUserShow

![](https://i.imgur.com/JYkNu0a.png)

## Direct Message Page/ Friends Page
* UsersDirectMessagesContainer
  * DirectMessagesUsers

![](https://i.imgur.com/fcTw4ya.png)

## Friends Page
* FriendsShowPageIndex
  * FriendForm

![](https://i.imgur.com/3rlg3Dq.png)