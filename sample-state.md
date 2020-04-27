```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "project_pro",
                boardIds: [1, 2, 3],
                authoredCommentIds: [1, 2]
            },
            2: {
                id: 2,
                username: "party_planner",
                boardIds: [2],
                authoredCommentIds: []
            }
        },
        boards: {
            1: {
                id: 1,
                title: "New app feature",
                description: "Adding new functionality to our already amazing app",
                background_image_url: "https://cdn.pixabay.com/photo/2016/12/01/18/17/mobile-phone-1875813_960_720.jpg",
                private: true,
                adminId: 1,
                memberIds: [5, 7, 8, 12],
                listIds: [1, 3]
            },
            2: {
                id: 2,
                title: "Mindy's birthday planning",
                description: "My best friend is turning 30!",
                background_image_url: "https://cdn.pixabay.com/photo/2014/06/30/11/40/birthday-cake-380178_960_720.jpg",
                private: false,
                adminId: 2,
                memberIds: [1],
                listIds: [2]
            },
            3: {
                id: 3,
                title: "Hiring a new dev",
                description: "",
                background_image_url: "https://cdn.pixabay.com/photo/2020/04/19/23/27/switzerland-5065859_960_720.jpg",
                private: true,
                adminId: 1,
                memberIds: [5, 8],
                listIds: []
            }
        },
        lists: {
            1: {
                id: 1,
                title: "Bugs",
                boardId: 1,
                cardIds: [1, 3]
            },
            2: {
                id: 2,
                title: "Party supplies",
                boardId: 2,
                cardIds: [2]
            },
            3: {
                id: 3,
                title: "Milestones",
                boardId: 1,
                cardIds: []
            },
        },
        cards: {
            1: {
                id: 1,
                title: "Translation issue",
                description: "When translating to Spanish, tildes do not display",
                dueDate: '2020-07-27T00:00:00.000Z',
                listId: 1,
                commentIds: []
            },
            2: {
                id: 2,
                title: "Piñata",
                description: "I know it's a 30th birthday but she LOVES these",
                dueDate: '2020-06-14T00:00:00.000Z',
                listId: 2,
                commentIds: [1]
            },
            3: {
                id: 3,
                title: "Typo on sign-in page",
                description: "",
                dueDate: '2020-05-03T00:00:00.000Z',
                listId: 1,
                commentIds: [2]
            },
        },
        comments: {
            1: {
                id: 1,
                body: "I love the pinata idea! I can pick this up on Thursday.",
                authorId: 1,
                cardId: 2
            },
            2: {
                id: 2,
                body: "Uh-oh. I think this was my mistake. I'll get it fixed pronto.",
                authorId: 1,
                cardId: 3
            },
        }
    },
    errors: {
        login: ["Incorrect username or password"],
        boardForm: ["You already have a board with that name"],
        session: ["Please log in to access to that page"]
    },
    session: { currentUserId: 1 },
    ui: {
        modal: true/false,
        boardOwner: true/false
    }
}