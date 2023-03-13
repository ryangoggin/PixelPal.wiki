# Example Redux State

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
       channels: {
         [channelId]: {
           id: 1,
           name: "Channel",
           description: "This is a channel",
           messages: {
             [messageId]: {
               id: 1,
               content: "This is a message",
               timestamp: 2023-03-12 12:00:00.000000,
               reactions: [
                 [reactionId]: {
                   id: 1,
                   userId: 1,
                   emoji: <unicode for emoji>
                 }
               ]
             }
           }
         }
       },
       members: {
         [memberId]: memberData
       }  
     },
     allUserServers: {
       [serverId]: serverData 
     }
   },
   session: {
      user: {
         id: 1,
         username: 'Demo-Lition#1234'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```
