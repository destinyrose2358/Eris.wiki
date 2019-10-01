```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "wiston_derpius",
        email: "wistonderpius9876@gmail.com",
        roleIds: [1]
      },
      2: {
        id: 2,
        username: "maryllyn_classy",
        email: "maryllynclass2002@gmail.com",
        roleIds: []
      }
    },
    servers: {
      1: {
        id: 1,
        title: "Fun Run",
        ownerId: 2,
        memberIds: [1, 2]
      }
    },
    channels: {
      1: {
        id: 1,
        title: "general",
        serverId: 1
      }
    },
    messages: {
      1: {
        id: 1,
        body: "hi Maryllyn, how are you?",
        authorId: 1,
        serverId: 1
      },
      2: {
        id: 2,
        body: "Oh, I didn't give you the role yet. Ha.",
        authorId: 1,
        serverId: 1
      }
    },
    roles: {
      1: {
        id: 1,
        name: "Gold",
        color: "D4AF37",
        serverId: 1
      }
    },
    restrictions: {
      1: {
        id: 1,
        channelId: 1,
        roleId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Wrong username or password"],
    messageForm: ["There is a 255 character limit for messages"]
  },
  session: {
    currentUserId: 1
  }
}
```