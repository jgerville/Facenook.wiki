### Viewing User 5's wall as User 1. Only User 21 has posted on it:
```javascript
{
  entities: {
    posts: {
      92: {
        id: 92,
        wallId: 5,
        authorId: 21,
        parentPostId: null/undefined,
        body: "Happy belated birthday, son!"
        createdAt: 05/23/21,
        updatedAt: 05/23/21
      },
      83: {
        id: 83,
        wallId: 5,
        authorId: 21,
        parentPostId: null/undefined,
        body: "Don't forget to buy some milk!"
        createdAt: 05/12/21,
        updatedAt: 05/12/21
      }
    },
    users: {
    // the users fetched to the state are:
    //   * anyone who posted on this wall
    //   * anyone who liked a post on this wall
    //   * the current user
    //   * the user whose wall it is
      1: {
        id: 1,
        fname: "Noel",
        lname: "Dorobek"
      },
      5: {
        // we see extra information about a user when viewing their wall
        id: 5,
        fname: "Ignatius",
        lname: "Reilly",
        birthday: "05/05/95",
        hometown: "New Orleans",
        createdAt: "12/03/18"
      },
      21: {
        id: 21,
        fname: "Momma",
        lname: "Reilly"
      }
    },
    likes: {
      12: {
        id: 12,
        userId: 21,
        postId: 92,
        type: 2
      }
      3: {
        id: 3,
        userId: 21,
        postId: 83,
        type: 0
      }
    },
    friendreqs: {
      91: {
        id: 91,
        senderId: 5,
        targetId: 1
      },
      103: {
        id: 103,
        senderId: 1,
        targetId: 5
      },
      73: {
        // because there isn't a matching friendreq yet, this friendreq is displayed to user 1
        id: 73,
        senderId: 21,
        targetId: 1
      }
    }
  },
  ui: {
    dark: true/false,
    modal: true/false,
    loading: true/false
  },
  errors: {},
  session: { currentUserID: 1 }
}
```