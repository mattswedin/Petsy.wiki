   ```{
      entities: {
        users: {
          1: {
            id: 1,
            username: "monky456",
            email: "monky465@gmail.com",
          },
      2: {
        id: 2,
        username: "casper4u",
        email: "sydneywebster@yahoo.com",
      },
    },
    review: {
      11: {
        id: 1,
        title: "OMG I love Charlie!",
        body: "I am so happy to have Charlie in my life now.",
        author_id: 1,
    },
    pet: {
        1: {
           id: 1, 
           name: "Charlie",
           owner_id: 1
           color: "Redish Gold",
           class: "Mammal",
           species: "Dog",
            }
        }
      },
      ui: {
        loading: true/false,
        modal: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        petForm: ["Pet name cannot be blank"],
        reviewForm: ["Body cannot be blank"],
      },
      session: { currentUserId: 1 }
    }
