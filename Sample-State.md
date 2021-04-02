```javascript
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "snapshot",
        email: "hey@email.com"
      },
      8: {
        id: 8,
        username: "amandaPhotos",
        email: "amanda@email.com"
      }
    },
    posts: {
      22: {
        id: 22,
        title: "Sunset",
        description: "Sunset at the Golden Gate Bridge",
        userId: 2,
        createdAt: "01-20-2021"
      },
      32: {
        id: 32,
        title: "Transamerica Tower",
        description: "Looking up the Transamerica Tower",
        userId: 22,
        createdAt: "05-13-2020"
      }
    }, 
    follows: {
      2: {
        id: 2,
        followerId: 10
      },
      10: {
        id: 2,
        followerId: 10
      } 
    }
  },
  session: {
    currentUserId: 22,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Must select a photo for upload"],
  }
}

```

