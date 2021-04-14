```javascript
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "snapshot"
      },
      8: {
        id: 8,
        username: "amandaPhotos"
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
        id: 100
        followedId: 2,
        followerId: 10
      },
      10: {
        id: 102
        followedId: 10,
        followerId: 2
      } 
    }
  },
  session: {
    id: 22,
  },
  ui: {
    loading: false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    posts: ["Must select a photo for upload"],
  }
}

```

