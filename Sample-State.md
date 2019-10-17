```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "wiston_derpius",
        email: "wistonderpius9876@gmail.com",
        profilePicture: "https://www.tynker.com/projects/screenshot/5be44859c762c1449610d20b/derp-derpy-derp-derp-derp-derp-derpy-deeerrrrrpppp.png",
        roleIds: [1]
      },
      2: {
        id: 2,
        username: "maryllyn_classy",
        email: "maryllynclass2002@gmail.com",
        profilePicture: "https://www.lunss.com/uploads/product/1/X/1X189/Lavender-Off-the-Shoulder-Long-Ball-Gown-Pageant-Dress-with-High-Slit-1.jpg",
        roleIds: []
      }
    },
    servers: {
      1: {
        id: 1,
        title: "Fun Run",
        icon: "https://wyo4news.com/wp-content/uploads/2019/04/Run-With-The-Badges.jpg"
        ownerId: 2,
        memberIds: [1, 2],
        channelIds: [1],
        roleIds: [1]
      }
    },
    channels: {
      1: {
        id: 1,
        title: "general",
        serverId: 1,
        messageIds: [1, 2],
        roleRestrictionIds: [1]
      },
      2: {
        id: 2,
        title: "",
        messageIds: [3],
        memberIds: [1, 2]
    },
    messages: {
      1: {
        id: 1,
        body: "hi Maryllyn, how are you?",
        authorId: 1,
        channelId: 1
      },
      2: {
        id: 2,
        body: "Oh, I didn't give you the role yet. Ha.",
        authorId: 1,
        channelId: 1
      },
      3: {
        id: 3,
        body: "Leave me alone.",
        authorId: 2,
        channelId: 2
      }
    },
    roles: {
      1: {
        id: 1,
        name: "Gold",
        color: "D4AF37",
        serverId: 1,
        restrictedChannelIds: [1]
      }
    }
  },
  ui: {
    loading: true/false,
    focusedServerId: null,
    focusedChannelId: 2
  },
  errors: {
    session: [],
    server: ["The title must be unique"]
  },
  session: {
    currentUserId: 1,
    serverIds: [1],
    channelIds: [2]
  }
}
```