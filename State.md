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
        username: "sammy_the_redux_slug",
        email: "sammy@ucsc.edu",
      }
    },
    questions: {
      21: {
        title: "How do make a component in React?",
        id: 21,
        questioner_id: 1,
        tags_id: [1, 3],
        description: "I'm having trouble starting my first React component. Any pointers. Thanks.",
        solved: false,
        has_answers: true,
      },
      199: {
        title: "Why is React so cool?",
        id: 199,
        questioner_id: 2,
        tags_id: [1, 3],
        description: "Answer me dudes?",
        solved: false,
        has_answers: false,
      }
    },
    answers: {
      9: {
        id: 9,
        question_id: 21,
        answerer_id: 82,
        description: "Study react docs bro",
      }
    },
    comments: {
      10: {
        id: 10,
        question_id: 21,
        description: "How does this question work?",
        answer_id: null,
        user_id: 1,
      },
      12: {
        id: 12,
        question_id: null,
        user_id: 1,
        answer_id: 21,
        description: "Just keep at it my friend.",
      }
    },
    tags: {
      10: {
        id: 10,
        tag_name: "JavaScript",
      },
      15: {
        id: 15,
          tag_name: "React",
      }
    },
    associations: {
      34: {
        id: 34,
        question_id: 1,
        tag_id: [10, 15]
      }
    },
    upvote: {
       1: {
         id: 1,
         comment_id: null,
         question_id: null,
         answer_id: 100,
         user_id: [1, 3, 50]
       }
    }, 
    downvote: { 
       1: {
         id: 1,
         comment_id: null,
         question_id: null,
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