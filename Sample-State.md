```
{
  entities: {
    questions: {
      1: {
        id: 1,
        body: "Do you vegetables",
        authorId: 1,
      },
      2: {
        id: 2,
        body: "Do you like water",
        authorId: 2,
      }
    },
    users: {
      1: {
        id: 1,
        username: "Superman",
        authoredQuestions: [1],        
      },
      2: {
        id: 2,
        username: "WonderWoman",
        authoredQuestions: [2],  
      }
    },
    Answers: {
      1: {
        answererId: 1,
        questionId: 2,
      },
      2: {
        answererId: 2,
        questionId: 1,
      }
    }
  },
  ui: {
    loading: true/false,
    modal : "modal1"
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
    answerForm: ["Answer body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```