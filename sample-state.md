```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "projpro@initech.com",
                username: "project_pro",
                adminedBoardIds: [1, 2, 3]
            },
            2: {
                id: 2,
                email: "livelaughlove91@yahoo.com",
                username: "party_planner",
                adminedBoardIds: [2]
            }
        },
        boards: {
            1: {
                id: 1,
                title: "New app feature",
                description: "Adding new functionality to our already amazing app",
                bgpBigUrl: "https://images.unsplash.com/photo-1555099962-4199c345e5dd?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgpSmallUrl: "https://images.unsplash.com/photo-1555099962-4199c345e5dd?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgpAltText: "turned-on gray laptop computer",
                adminId: 1,
                memberIds: [5, 7, 8, 12],
                listOrder: [1, 3]
            },
            2: {
                id: 2,
                title: "Mindy's birthday planning",
                description: "My best friend is turning 30!",
                bgpBigUrl: "https://images.unsplash.com/photo-1464692805480-a69dfaafdb0d?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgpSmallUrl: "https://images.unsplash.com/photo-1464692805480-a69dfaafdb0d?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgpAltText: "balloon in sky",
                adminId: 2,
                memberIds: [1],
                listOrder: [2]
            },
            3: {
                id: 3,
                title: "Hiring a new dev",
                description: "",
                bgpBigUrl: "",
                bgpSmallUrl: "",
                bgpAltText: "",
                adminId: 1,
                memberIds: [5, 8],
                listOrder: []
            }
        },
        lists: {
            1: {
                id: 1,
                title: "Bugs",
                boardId: 1,
                cardOrder: [1, 3]
            },
            2: {
                id: 2,
                title: "Party supplies",
                boardId: 2,
                cardOrder: [2]
            },
            3: {
                id: 3,
                title: "Milestones",
                boardId: 1,
                cardOrder: []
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
                dueDate: null,
                listId: 2,
                commentIds: [1]
            },
            3: {
                id: 3,
                title: "Typo on sign-in page",
                description: "",
                dueDate: '2020-06-14T00:00:00.000Z',
                listId: 1,
                commentIds: [2]
            },
        },
        comments: {
            1: {
                id: 1,
                body: "I love the pinata idea! I can pick this up on Thursday.",
                authorId: 1,
                cardId: 2,
                createdAt: "2020-07-02T18:50:52.827Z",
                updatedAt: "2020-07-02T18:50:52.827Z"
            },
            2: {
                id: 2,
                body: "Uh-oh. I think this was my mistake. I'll get it fixed pronto.",
                authorId: 1,
                cardId: 3,
                createdAt: "2020-06-22T18:50:52.852Z",
                updatedAt: "2020-07-01T12:42:17.231Z"
            },
        }
    },
    errors: {
        session: ["Incorrect username or password"],
        board: ["Title can't be blank"],
        card: [],
        comment: [],
        image: [],
        list: [],
    },
    session: { currentUserId: 42 },
    ui: {
        admin: true/false,
        loading: true/false,
        modal: ["cardShow", 3],
        dropdown: "",
        images: [
            {
                alt: "man riding motorcycle at the road during daytime",
                full: "https://images.unsplash.com/photo-1558981420-87aa9dad1c89?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                small: "https://images.unsplash.com/photo-1558981420-87aa9dad1c89?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0"
            },
            {
                alt: "several pineapples at a party",
                full: "https://images.unsplash.com/photo-1496843916299-590492c751f4?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                small: "https://images.unsplash.com/photo-1496843916299-590492c751f4?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0"
            }
        ]
    }
}