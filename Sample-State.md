``` 
entities: {
        users: {
            1: {
                id: 1,
                username: 'slacker123',
                email: 'iamslacker123@gmail.com',
                name: 'Sammy Slacker',
                workspaces: [1,2],
                channels: [1,3,4]
            },
            2: {
                id: 2,
                username: 'bananapeeler',
                email: 'bananasforlife@yahoo.com',
                name: 'Bob Bananas',
                workspaces: [1],
                channels: [1,3,4]
            },
            3: {
                id: 3,
                username: 'EveA',
                email: 'eveai@aa.io',
                name: "Eve Ai",
                workspaces: [1],
                channels: [1,3]
            }
        },
        workspaces: {
            1: {
                id: 1,
                workspaceName: 'AA'
            },
            2: {
                id: 2,
                workspaceName: 'HR'
            },
            3: {
                id: 3,
                workspaceName: 'GA'
            },
        },
        channels: {
            1: {
                id: 1,
                channelName: "Michelle's Circle",
                channelTopic: "Best Circle",
                privateMessage: 0,
                workspaceId: 1
            },
            2: {
                id: 2,
                channelName: "Not so cool people",
                channelTopic: "We want to get into AA",
                privateMessage: 0,
                workspaceId: 2
            },
            3: {
                id: 3,
                channelName: "AA All",
                channelTopic: "Open discussion",
                privateMessage: 0,
                workspaceId: 1
            },
            4: {
                id: 4,
                channelName: "Bob Bananas",
                channelTopic: "Private Message",
                privateMessage: 1,
                workspaceId: 1
            }
        },
        workspaceMemberships: {
            1: {
                id: 1,
                userId: 1,
                workspaceId: 1
            },
            2: {
                id: 2,
                userId: 2,
                workspaceId: 1
            },
            3: {
                id: 3,
                userId: 1,
                workspaceId: 2
            },
            4: {
                id: 4,
                userId: 3,
                workspaceId: 1
            }
        },
        messages: {
            1: {
                id: 1,
                body: "First!",
                userId: 1,
                channelId: 1,
                workspaceId: 1,
                createdAt: {'Wed Jan 01 2020 21:37:10 GMT-0800 (Pacific Standard Time)'},
                updatedAt: {'Wed Jan 01 2020 21:37:10 GMT-0800 (Pacific Standard Time)'}
            },
            2: {
                id: 2,
                body: "Second!",
                userId: 2,
                channelId: 1,
                workspaceId: 1,
                createdAt: {'Wed Jan 01 2020 21:40:10 GMT-0800 (Pacific Standard Time)'},
                updatedAt: {'Wed Jan 01 2020 21:40:10 GMT-0800 (Pacific Standard Time)'}
            },
            3: {
                id: 3,
                body: "Wow I love to stack!",
                userId: 3,
                channelId: 1,
                workspaceId: 1,
                createdAt: {'Wed Jan 01 2020 21:40:20 GMT-0800 (Pacific Standard Time)'},
                updatedAt: {'Wed Jan 01 2020 21:40:20 GMT-0800 (Pacific Standard Time)'}
            }
        },
    ui: {
        messagesLoading: false,
        filesLoading: false
    },
    errors: {
        workspace: ["We couldn’t find your workspace. If you can’t remember your workspace’s address, we can send you a reminder."],
        login: ["Sorry, you entered an incorrect email address or password."]
    },
    session: {
        currentUserId: 2
    }
```