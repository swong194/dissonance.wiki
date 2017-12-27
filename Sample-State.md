State


```javascript
{
  entities: {
    friends: {
      1: {
        id:1,
        username: 'firstUser',
        status: 'online',
        icon: 'default.jpeg'
      },
      2: {
        id:2,
        username: 'secondUser',
        status: 'offline',
        icon: 'default.jpeg'
      },
      3: {
        id:3,
        username: 'thirdUser',
        status: 'away',
        icon: 'dragon.jpeg'
      },
      4: {
        id:4,
        username: 'fourthUser',
        status: 'online',
        icon: 'hellokitty.jpeg'
      },
      5: {
        id:5,
        username: 'differentName',
        status: 'online',
        icon: 'default.jpeg'
      }
    },
    servers: {
      1: {
        id: 1,
        textChannels: [1,2],
        users: [1,2,3]
        serverOwner: 1
      }
      2: {
        id: 2,
        textChannels: [3],
        users: [3,4],
        serverOwner: 3
      }
    },
    textChannels: {
      1: {
        id:1,
        chatLog:1,
        owner: 2,
        name: 'coolChannel',
        messages: [1,2,3]
      },
      2: {
        id:2,
        chatLog:2,
        owner: 1,
        name: 'channelOfFun',
        messages:[4]
      },
      3: {
        id:3,
        chatLog:3,
        owner: 2,
        name: 'coolChannel',
        messages:[]
      },
      4: {
        id:4,
        chatLog: 4,
        owner: [1,2],
        messages:[5,6]
      }
    },
    messages:{
      1:{
        id:1,
        owner: 1
        body: 'HELLO WORLD',
        date: 'December, 19, 2017'
      },
      2:{
        id:2,
        owner:1,
        body: 'HOW IS EVERY1?',
        date: 'December, 19, 2017'
      }
      3:{
        id:3,
        owner:2,
        body: 'stop the caps please',
        date: 'December, 20, 2017'
      }
      4:{
        id:4,
        owner:3,
        body: 'testing testing'
        date: 'December, 20, 2017'
      },
      5:{
        id:5,
        owner: 1,
        body: 'hello user2',
        date: 'December, 20, 2017'
      },
      6:{
        id:6,
        owner: 2,
        body: 'hello user1',
        date: 'December, 20, 2017'
      }
    },
    directMessageServer: {
      1:{
        id:1,
        owner: [1,2]
        textChannel: 4
      }
    }
  },
  ui: {
    loading: true/false,
    serverPage: true/false,
    friendPage: true/false,
    directMessagePage: true/false
  },
  session: {
    errors: {
      login: ["Incorrect username/password combination"]
    },
    currentUser: {
      id: 1,
      username: 'firstUser',
      friends: [1,2,3,4],
      directMessageServer:[1],
      pendingFriends:[5],
      blocked:[],
      userServers: [1,2],
      icon: 'coolimg.jpeg',
      status: 'online'
    }
  }
}
- Direct Messages will be a special server, each peer to peer direct message will be a text channel in itself

- Direct Message server will display a list of persons who have made a direct message instead of displaying text channels
