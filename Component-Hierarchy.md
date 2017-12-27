# Dissonance Component Hierarchy

## Pages
1. Log In
2. Sign Up
3. Main Server Page
4. Direct Message Page
5. Friends Page

## General
* `Root`
  * `App`
    * `Session`
    * `NavBar` (serverContainer)
    * `Main` (components)

## Session Form
* SessionFormContainer - state: session + currentUser, state: session: errors
  * NewUserForm
    * `Route`: /#/signup
  * SessionForm - state: session + currentUser
    * `Route`: /#/login

## NavBar (Server Page / Direct Message Page / Friend's Page)
* `Navbar`
  * `Route`: /
  * `Components`: 
    * ServerIndexContainer + ServerIndex
      * DirectMessages
      * Servers + ServerForm
      * ServerForm

## ServerForm
  * NewServerForm
    * `Routes`: /servers
    * Components:
      * ServerFormContainer + ServerForm
  * EditServerForm
    * `Routes`: /servers/:serverId
    * serverFormContainer + ServerForm

## Servers - Custom
  * ServersIndexContainer + ServerIndex
  * `State`: servers, users
  * `Route`: /servers/:serverId
  * components:
    * ServerIndexItems - state: users[:id], server[:id], ui

## Servers - Main
  * DirectMessagesIndexContainer + DirectMessagesIndex
  * `State`: servers, users
  * `Route`: /servers/@me
  * components:
    * DirectMessagesIndexItems, textchannel[:id], users[:id], server[:id], messages[textChannelId], ui

## TextChannels
  * `Routes`: /servers/:serverId/:textChannelId
  * TextChannelIndexContainer + TextChannelIndex
  * components:
    * TextChannelIndexItem
      * `state`: textchannel[:id], messages[textChannelId], ui