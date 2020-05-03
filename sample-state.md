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
                bgp_big_url: "https://images.unsplash.com/photo-1555099962-4199c345e5dd?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgp_small_url: "https://images.unsplash.com/photo-1555099962-4199c345e5dd?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgp_alt_text: "turned-on gray laptop computer",
                adminId: 1,
                memberIds: [5, 7, 8, 12],
                listIds: [1, 3]
            },
            2: {
                id: 2,
                title: "Mindy's birthday planning",
                description: "My best friend is turning 30!",
                bgp_big_url: "https://images.unsplash.com/photo-1464692805480-a69dfaafdb0d?ixlib=rb-1.2.1&q=85&fm=jpg&crop=entropy&cs=srgb&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgp_small_url: "https://images.unsplash.com/photo-1464692805480-a69dfaafdb0d?ixlib=rb-1.2.1&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=400&fit=max&ixid=eyJhcHBfaWQiOjEzMTUxNH0",
                bgp_alt_text: "balloon in sky",
                adminId: 2,
                memberIds: [1],
                listIds: [2]
            },
            3: {
                id: 3,
                title: "Hiring a new dev",
                description: "",
                bgp_big_url: "",
                bgp_small_url: "",
                bgp_alt_text: "",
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
        session: ["Incorrect username or password"],
        board: ["Title can't be blank"],
    },
    session: { currentUserId: 42 },
    ui: {
        loading: true/false,
        modal: "newBoard",
        admin: true/false,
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