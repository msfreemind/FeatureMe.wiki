```javascript
{
  entities: {
    videos: {
      1: {
        id: 1,
        title: "Highlights from my Paris trip",
        description: "I had a great time in Paris. Thought I'd share some of the highlights!",
        videoUrl: "",
        thumbnailUrl: "",
        author: "Sarah",
      },
      2: {
        id: 2,
        title: "My thoughts on Aristotle's ethics",
        description: "This is my own impressions of the some of his ethics, especially Aristotle's views on pride",
        videoUrl: "",
        thumbnailUrl: "",
        author: "iceman",
      },
      3: {
        id: 3,
        title: "Is this a Bluejay?",
        description: "Spotted in my backyard today",
        videoUrl: "",
        thumbnailUrl: "",
        author: "rick134",
      }
    },
    reactions: {
      27: {
        id: 27,
        user_id: 5,
        video_id: 44,
        like: false
      },
      55: {
        id: 2,
        user_id: 74,
        video_id: 20,
        like: true
      },
      112: {
        id: 33,
        user_id: 81,
        video_id: 43,
        like: false
      }
    },
    comments: {
      3: {
        id: 17,
        text: "How did you get up so high at 1:34?",
        author: "Mark",
        video_id: 22
      },
      42: {
        id: 14,
        text: "I love this! The bass is excellent.",
        author: "Iceman45",
        video_id: 18
      },
      11: {
        id: 52,
        text: "Audio quality isn't the greatest",
        author: "Space Cowboy",
        video_id: 3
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