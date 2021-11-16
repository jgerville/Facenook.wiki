### Viewing User 5's wall as User 1. Only User 21 has posted on it:
```javascript
{
  entities: {
    posts: {
    // the posts fetched are:
    //   * only posts with wall-id === the wall's user's id (5)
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
        targetId: 1,
        accepted: true
      },
      73: {
        // because it hasn't been accepted or rejected yet, this friendreq is displayed to user 1
        id: 73,
        senderId: 21,
        targetId: 1,
        accepted: false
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

### Viewing the newsfeed as User 1. :
```javascript
{
  entities: {
    posts: {
    // the posts fetched are:
    //   * all posts with wallId === the current user's id
    //   * all posts existing on walls of the current user's friends
    //   * given enough time to implement, posts shown will be filtered somehow, maybe by #likes
      138: {
        id: 138,
        wallId: 1,
        authorId: 5,
        parentPostId: 132,
        body: "No just you"
        createdAt: 11/28/21,
        updatedAt: 11/28/21
      },
      132: {
        id: 132,
        wallId: 1,
        authorId: 1,
        parentPostId: null/undefined,
        body: "Is anyone else snowed in?"
        createdAt: 11/28/21,
        updatedAt: 11/28/21
      },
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
    //   * the current user's friends
    //   * anyone who liked a post on this wall
    //   * the current user
      1: {
        id: 1,
        fname: "Noel",
        lname: "Dorobek"
      },
      5: {
        id: 5,
        fname: "Ignatius",
        lname: "Reilly",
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
        targetId: 1,
        accepted: true
      },
      73: {
        // because it hasn't been accepted or rejected yet, this friendreq is displayed to user 1
        id: 73,
        senderId: 21,
        targetId: 1,
        accepted: false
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