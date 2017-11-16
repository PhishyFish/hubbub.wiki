# Sample State
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "pnut",
        img_url: "https://pbs.twimg.com/profile_images/286532698/pavatar_400x400.jpg",
        servers: [1, 2, 9],
        friends: [2, 3, 4]
      },
      2: {
        id: 2,
        username: "sheepie",
        img_url: "https://lh3.googleusercontent.com/UNSmvtksThUdgOsHwUdUW4lEu-lTmUQwUqtpQgbcy1ccnUt7RCS8H8OW9XXE6DFf6M7P1ffWjUnAxOG2NP0",
        servers: [2, 7, 13, 19],
        friends: [2]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Cute Animal Gifs",
        img_url: "https://i.pinimg.com/736x/88/28/2f/88282f400826fb44788faea52039c124--smiling-dogs-corgi-dog.jpg",
        channels: [1, 3, 4],
        users: [1, 2, 5, 7, 8]
      },
      2: {
        id: 2,
        name: "Chill Beats",
        img_url: "http://www.progarchives.com/forum/uploads/32411/Laptop_Music_Cat.jpg",
        channels: [2],
        users: [1, 2, 6, 12, 19]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "#general",
        server_id: 1,
        messages: [2, 3, 4, 8]
      },
      2: {
        id: 2,
        name: "#general",
        server_id: 2,
        messages: [1, 5, 6, 7]
      }
    },
    messages: {
      1: {
        id: 1,
        body: "i'm really into triphop right now!",
        created_at: "2017-11-16 04:02:40 -0800",
        author_id: 1,
        channel_id: 2
      },
      2: {
        id: 2,
        body: "aww those cats are adorable :)",
        created_at:"2017-11-17 08:08:56 -0800",
        author_id: 1,
        channel_id: 1
      }
    },
    direct_messages: {
      1: {
        id: 1,
        messages: [15, 17, 38],
        users: [1, 2]
      },
      2: {
        id: 2,
        messages: [20, 21, 22, 26, 40],
        users: [1, 4, 5, 8]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Password must be at least 6 characters"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "pnut",
      img_url: "https://pbs.twimg.com/profile_images/286532698/pavatar_400x400.jpg",
      servers: [1, 2, 9]
    }
  }
}
```