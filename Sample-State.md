State


```javascript
{
  entities: {
    friends: [1,2,3],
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
        owner: 2,
        name: 'coolChannel',
        messages: [1,2,3]
      },
      2: {
        id:2,
        owner: 1,
        name: 'channelOfFun',
        messages:[4]
      },
      3: {
        id:3,
        owner: 2,
        name: 'coolChannel',
        messages:[]
      },
      4: {
        id:4,
        name: 'general',
        owner: 1,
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
      19:{
        id:1,
        owner: 1
        textChannel: 4
      }
    }
  },
  ui: {
    serverCreationModal: true/false,
    serverUpdateModal: true/false,
  },
  session: {
    errors: {
      login: ["Incorrect username/password combination"]
    },
    currentUser: {
      id: 1,
      username: 'firstUser',
    }
  }
}
