```javascript
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Highlights from my Paris trip",
        url: "",
        authorId: 11,
      },
      2: {
        id: 2,
        title: "My thoughts on Aristotle's ethics",
        url: "",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "Is this a Bluejay?",
        url: "",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "rick134",       
      },
      25: {
        id: 25,
        username: "iceman",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoForm: ["Video title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```