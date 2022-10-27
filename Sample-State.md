```javascript
{
  entities: {
    rides: {
      1: {
        id: 1,
        dateTime: "2022-02-02 017:02:36 UTC",
        title: “Big loop in Annadel Park”,
        description: "Legs were a bit tired, so took it easy. Autumn colors starting to come out.",
        athleteId: 1,
        distance: 25.4,
        movingTime: 1:42:46,
        elevation: 587,
        GPXFile: "./assets/gpx/annadel24334.gpx"
      },
      2: {
        id: 2,
        dateTime: "2022-03-13 015:12:36 UTC",
        title: “Recovery ride with Justin”,
        description: "Easy spin after a tough race weekend.",
        athleteId: 3,
        distance: 13.6,
        movingTime: 1:13:26,
        elevation: 287,
        GPXFile: "./assets/gpx/recovery42343.gpx"
      },
      3: {
        id: 3,
        dateTime: "2022-05-21 012:48:01 UTC",
        title: “To the peak of Jack London”,
        description: "Big climb and epic descent.",
        athleteId: 1,
        distance: 39.0,
        movingTime: 2:54:03,
        elevation: 1201,
        GPXFile: "./assets/gpx/jlondon42334.gpx"
      }
    },
    users: {
      11: {
        id: 11,
        username: “racerman5000”,
        email: "racerman@hotmail.com",
        profilePic: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        passwordDigest: "034jfu94jfoifjkodfksdfsdf",
        sessionToken: "2089jf9jufddioswfjds"
      },
      25: {
        id: 25,
        username: “bikesrule143”,
        email: "velomonster@netscape.com",
        profilePic: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        passwordDigest: "f39084fjh93jfiksdfsdfsdf",
        sessionToken: "02juf92fujidojfdso"
      }
    },
    kudos: {
        1: {
           id: 1,
           giverId: 1,
           rideId: 3
        }
    },
    follows: {
        1: {
           id: 1,
           followerId: 11,
           followedId: 25
        }
    },
    comments: {
        1: {
           id: 1,
           body: "Wow you have svelte legs brah.",
           commenterId: 25,
           rideId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: [“Incorrect username/password combination”],
    commentForm: [“Comment cannot be blank”],
    rideForm: ["Ride must have title and either a GPX file or distance and time."]
  },
  session: { currentUserId: 25 }
}
```