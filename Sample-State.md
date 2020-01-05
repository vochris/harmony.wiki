```javascript
{
  entities: {
    users: {
      10: {
        id: 10,
        username: CurrySoup,
        serverIds: [1, 3],
        friendIds: [11]
      },
      11: {
        id: 11,
        username: NiceSoup,
        serverIds: [1, 2, 3],
        friendIds: [10, 12]
      },
      12: {
        id: 12,
        username: SoupPurrMan,
        serverIds: [1]
        friendIds: [10]
      },
    },
    servers: {
      1: {
        id: 1,
        name: "Gaming with Friends",
        userIds: [10, 11, 12],
        ownerId: 10
      },
      2: {
        id: 2,
        name: "Chris's Server",
        userIds: [11],
        ownerId: 11
      },
      3: {
        id: 3,
        name: "School and Stuff",
        userIds: [10, 11],
        ownerId: 10
      }
    },
    messages: {
      1200: {
        id: 1200,
        body: "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
        author_id: 10
      },
      1201: {
        id: 1201,
        body: "@here Do you guys want to play some Overwatch?",
        author_id: 11
      },
      1202: {
        id: 1202,
        body: "I'm down after I finish my homework!",
        author_id: 12
      },
      1203: {
        id: 1203,
        body: "@CurrySoup Dude, how did you do #3 on today's homework?",
        author_id: 11
      },
      1204: {
        id: 7,
        body: "So I applied this specific formula to get another equation...",
        author_id: 10
      }
    },
    channels: {
      30: {
        id: 30,
        name: "General",
        type: "Text",
        server_id: 1
      },
      31: {
        id: 31,
        name: "Game",
        type: "Voice",
        server_id: 1
      },
      30: {
        id: 32,
        name: "Study and Chill",
        type: "Voice",
        server_id: 3
      },
      33: {
        id: 33,
        name: "Hello World!",
        type: "Text",
        server_id: 2
      },
    }
  },
  session: {
    currentUserId: 10
  },
  errors: {
    signup: ["Username has already been taken"],
    login: ["Incorrect Username and/or Password"],
    serverForm: ["Server name is required"],
    channelForm: ["Channel name is required"]
       
}   
```