```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "jliversi",
                following: [3,9]
            }
            2: {
                id: 2,
                username: "gorterd",
                following: []
            }
        },
        projects: {
            1: {
                id: 1,
                user_id: 1,
                category: "code",
                title: "MVP List and Schema",
                imageUrl: "https://pm1.narvii.com/6373/fdeba7755b87b04a45e0b8ba269e2371c33f8b6f_hq.jpg",
                description: "tip, know-hows, and caution...",
                follows: 0
            }
            2: {
                id: 2,
                user_id: 1,
                category: "code",
                title: "Sample State",
                description: "",
                follows: 0
            }
            3: {
                id: 3,
                user_id: 1,
                category: "cook",
                title: "How to make coffee",
                videoUrl: "https://www.youtube.com/watch?v=dTwGkUUF2aA",
                description: "ingredients",
                follows: 999
            }
        },
        steps: {
            1: {
                id: 1,
                project_id: 1,
                step_name: "Step1: Hosting on Heroku",
                description: "create an account..."
            }
            2: {
                id: 2,
                project_id: 1,
                step_name: "Step2: MVP list",
                imageUrl: "https://pm1.narvii.com/6373/fdeba7755b87b04a45e0b8ba269e2371c33f8b6f_hq.jpg",
                description: ""
            }
            5: {
                id: 5,
                project_id: 3,
                step_name: "Pour Over",
                description: "First, bring cold water to boil..."
            }
            6: {
                id: 6,
                project_id: 3,
                step_name: "French Press",
                description: "..."
            }
        },
        comments: {
            1:{
                id: 1,
                project_id: 3,
                user_id: 2,
                body: "You should add how to toast."
            }
            2:{
                id: 2,
                parent_comment_id: 1,
                project_id: 3,
                user_id: 1,
                body: "I will, once I get an espresso machine."
            }
         }
    },
    ui: {
        loading: true/false,
    },
    errors: {
        login: ["Username or password incorrect"],
        Project: ["Project Title cannot be blank"],
        Step: ["Step name cannot be blank"],
        Comment: ["You must be logged in"]
    },
    session: {currentUUserID: 1}
}
```