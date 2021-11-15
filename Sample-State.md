### Viewing User 5's wall as User 1. Only User 21 has posted on it:
```javascript
{
  entities: {
    posts: {
      92: {
        id: 92,
        wall_id: 5,
        author_id: 21,
        parent_post_id: null/undefined,
        body: "Happy belated birthday, son!"
        created_at: 05/23/21,
        updated_at: 05/23/21
      },
      83: {
        id: 83,
        wall_id: 5,
        author_id: 21,
        parent_post_id: null/undefined,
        body: "Don't forget to buy some milk!"
        created_at: 05/12/21,
        updated_at: 05/12/21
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
        created_at: "12/03/18"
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
        user_id: 21,
        post_id: 92,
        type: 2
      }
      3: {
        id: 3,
        user_id: 21,
        post_id: 83,
        type: 0
      }
    },
    friendreqs: {
      91: {
        id: 91,
        sender_id: 5,
        target_id: 1
      },
      103: {
        id: 103,
        sender_id: 1,
        target_id: 5
      },
      73: {
        // because there isn't a matching friendreq yet, this friendreq is displayed to user 1
        id: 73,
        sender_id: 21,
        target_id: 1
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