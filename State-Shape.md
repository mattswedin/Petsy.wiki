   ```{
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
             }},
        review: {
          1: {
            id: 1,
            title: "OMG I love Charlie!",
            body: "I am so happy to have Charlie in my life now.",
            authorId: 1,
             }},
        pet: {
          1: {
            id: 1, 
            name: "Charlie",
            ownerId: 1
            color: "Redish Gold",
            kind: "Dog",
            size: "Medium",
            }
            },
        
