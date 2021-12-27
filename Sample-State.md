```
{
  entities: {
     users: {
        1: {
           id: 1,
           email: jsmith@example.com,
           firstName: John,
           lastName: Smith,
           birthday: 10/10/1998,
           profileImgId: 1,
           posts: [],
           images: [],
           friends: []
        },
        2:
           id: 2,
           email: joshl@example.com,
           firstName: Josh,
           lastName: Laikowski,
           birthday: 08/04/1998,
           profileImgId: 2,
           posts: [],
           images: [],
           friends: []
      }
      posts: 
         1: {
           id: 1,
           userId: 1,
           body: "This is the best website ever!",
           imageIds: []
         }
         2: {
           id: 2,
           userId: 2,
           body: "This website is OK! Here's picture of my cat!",
           imageIds: [1, 2, 3]
         }
      }
      notifications: {
          1: {
             id: 1,
             type: "Friend Request",
             link: "api/users/2"
          }
          2: {
             id: 2,
             type: "Friend Request",
             link: "api/users/3"
          }
      }
   
  }
  errors: {
      login: ["Invalid Login Credentials"]
  }
  session: { currentUserId: 1 }
}
```