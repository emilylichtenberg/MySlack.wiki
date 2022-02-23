```js
    {
        entities: {
            users: {
                1: {
                    id: 1,
                    email: 'email1@email.com',
                    displayName: 'name1',
                    title: 'title1',
                    status: 'available',
                    workspaceAdmin: [2],
                    // workspaces: [1,2],
                    messages: [2,4,5,7],
                    chatAdmin: [2],
                    // chats: [1,3,4],
                    reactions: [1]
                },
                2: {
                    id: 2,
                    email: 'email2@email.com',
                    displayName: 'name2',
                    title: 'title2',
                    status: 'available',
                    workspaceAdmin: [],
                    // workspaces: [1],
                    messages: [1,3],
                    chatAdmin: [],
                    // chats: [1,2],
                    reactions: [2]
                }
            },
            workspaces: {
                1: {
                    id: 1,
                    name: 'workspace1',
                    adminId: 2,
                    // members: [1,2,3]
                },
                2: {
                    id: 2,
                    name: 'workspace2',
                    adminId: 1,
                    // members: [1,2]
                }

            },
            subscriptions: {
                1: {
                    id: 1,
                    userId: 1,
                    workspaceId: 1
                },
                2: {
                    id: 2,
                    userId: 1,
                    workspaceId: 2
                },
                3: {
                    id: 3,
                    userId: 2,
                    workspaceId: 1
                }
            },
            messages: {
                1: {
                    id: 1,
                    body: 'Hi everyone!',
                    chatId: 1,
                    senderId: 1,
                    parentMessageId: null,
                    responses: [],
                    reactions: []
                },
                2: {
                    id: 2,
                    body: 'Is the React test on Friday?',
                    chatId: 2,
                    senderId: 2,
                    parentMessageId: null,
                    responses: [3],
                    reactions: []
                },
                3: {
                    id: 3,
                    body: 'yes i think so',
                    chatId: 2,
                    senderId: 1,
                    parentMessageId: 2,
                    responses: [],
                    reactions: [1]
                }
            },
            chats: {
                1: {
                    id: 1,
                    type: 'dm',
                    name: null,
                    description: null,
                    private: true,
                    adminId: null,
                    workspace_id: 1,
                    messages: [2,3]
                },
                2: {
                    id: 2,
                    type: 'channel',
                    name: 'nov2021cohort',
                    description: 'channel for the nov 2021 cohort',
                    private: false,
                    adminId: 1,
                    workspace_id: 1,
                    messages: [1]
                }
            },
            conversations:{
                1: {
                    id: 1,
                    chatId: 1,
                    userId: 1
                },
                2: {
                    id: 2,
                    chatId: 1,
                    userId: 2
                },
                3: {
                    id: 3,
                    chatId: 2,
                    userId: 1
                }
            },
            reactions: {
                1: {
                    id: 1,
                    alias: 'partyparrot',
                    messageId: 1,
                    reactorId: 1
                },
                2: {
                    id: 2,
                    alias: 'thumbsup',
                    messageId: 3,
                    reactorId: 2
                }
            }
        },

        session: {
            currentUser: 1
        },
        
        errors: {
            login: ['incorrect username/password'],
            chatName: ['channel name already in use']
        },

        ui: {
            loading: true/false
        }
    }

```