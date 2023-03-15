# PixelPal Redux State

```javascript
store = {
  
  users: {
     currentUser: {
        id: 1,
        username: "Demo-Lition#1234",
        email: "demo@aa.io",
        profilePic: "<picture URL>",
        allFriends: {
          [friendId]: friendData,
        }
     },
     allUsers: {
       [userId]: userData
     }
  },
  
  
  servers: {
    currentServer: {
      id: 1,
      ownerId: 1,
      name: "Server",
      description: "This is a server",
      serverPic: "<picture URL>",
      members: {
        [memberId]: memberData
      },
    },
    usersServers: {         // all
        [serverId]: serverData,
        [serverId]: serverData,
      }
    },

  
  channels: {
    allChannels: {
      [channelId]: {
        id: 1,
        name: 'exchannel',
        description: 'descdesc'
      },
      [channelId]: {
        id: 1,
        name: 'exchannel',
        description: 'descdesc'
      }
    },
    currentChannel: {
        id: 1,
        name: "Channel",
        description: "This is a channel",
    }
  },

  
  messages: {
    [messageId]: {
      id: 1,
      senderId: 1,
      content: "This is a message",
      timestamp: 2023-03-12 12:00:00.000000, 
      reactions: {
        [reactionId]: {
          id: 1,
          userId: 1,
          emoji: '<unicode for emoji>',
          messageId: 2
        },
        [reactionId]: {
          id: 2,
          userId: 2,
          emoji: '<unicode for emoji>',
          messageId: 2
        },
    }, 
    [messageId]: {
      id: 2,
      senderId: 1,
      content: "This is a message 2",
      timestamp: 2023-03-12 12:00:00.000000, 
      reactions: {
        [reactionId]: {
          id: 1,
          userId: 1,
          emoji: '<unicode for emoji>',
          messageId: 2
        },
     },
   },
 },
  

  emojis: {
    emojiId: {
      id: 1, 
      name: 'smile',
      url: '00x'
    },
    emojiId: {
      id: 1, 
      name: 'sad',
      url: '00x'
    }
  },

  session: {
     user: {
        id: 1,
        username: 'Demo-Lition#1234'
     }
  }
  }
}

```
