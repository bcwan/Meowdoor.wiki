```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bcwan",
        email: "bcwan@gmail.com",
      },
      82: {
        id: 82,
        username: "meowmers",
        email: "meow@spca.org",
      }
    },
    posts: {
      21: {
        title: "How do I feed a feral cat?",
        id: 21,
        user_id: 1,
        colony_id: 1,
        type: Question,
        description: "There's a friendly feral cat that lives near me. How do I feed it?",
        solved: false,
      },
    },
    answers: {
      9: {
        id: 9,
        post_id: 21,
        user_id: 82,
        description: "You need to take it easy. Feed the feral cat wet food. Make sure it's comfortable. No rush.",
      }
    },
    colonies: {
      9: {
        id: 9,
        colony_name: 700 Texas Street Cats,
        user_id: 82,
        health: 75,
        description: "In the north side of Potrero Hill, there are a group of cats that live in an abandoned home. 5 cats.",
      }
    },
    shifts: {
      33: {
        id: 33,
        colony_id: 10,
        user_id: 82,
        type: Feeding,
        active: True,
        description: "Please bring wet food for 9 cats.",
      }
    },
    cats: {
      10: {
        id: 10,
        name: Bonji,
        type: Siamese,
        user_id: 82,
        age: 5,
        gender: Male,
        health: 90,
        description: "Bonji is a Siamese cat. We named him after the famous Korean social media Siamese cat, Bonji.",
      }
    },
    comments: {
      10: {
        id: 10,
        colony_id: 21,
        description: "There's a couple of cats that live here. They are friendly",
        user_id: 1,
      },
    },
    upvote: {
       1: {
         id: 1,
         comment_id: null,
         post_id: null,
         colony_id: 1,
         answer_id: 100,
         user_id: [1, 3, 50]
       }
    }, 
    downvote: { 
       1: {
         id: 1,
         comment_id: null,
         post_id: null,
         colony_id: 5,
         answer_id: 100,
         user_id: [2, 4, 51]
       }
    }
  },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Incorrect username/password combination"],
      questionForm: ["Please fill out question textbox and description"],
      answerForm: ["Please fill an answer"]
  },
  session: { currentUserId: 88 }
}

```