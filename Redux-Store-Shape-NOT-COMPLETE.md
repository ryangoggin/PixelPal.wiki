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
      1: {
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
               [messageId]: messageData
             }
           }
         },
         members: {
           [memberId]: memberData
         }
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
