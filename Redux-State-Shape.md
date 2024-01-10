```
{
    session: {
        user: 1,
        matches: [2, ...],
        messageIds: [1, ...],
        allMessages: {
            byId: {
                7: {
                    content: "Hey, you're on fire.",
                    senderId: 1,
                    recipientId: 2,
                    createdAt:
                        "Wed Dec 31 1969 19:00:00 GMT-0500 (Eastern Standard Time)",
                },
                ...
            },
            allIds: [7, ...],
        },
    },
    users: {
        byId: {
            1: {
                username: "burninglog",
                profileImageUrl: "https://images.com/image-1",
                imageIds: [5, ...],
            },
            ...
        },
        allIds: [1, ...],
    },
    images: {
        byId: {
            1: {
                userId: 1,
                imageUrl: "http://images.com/image-16",
            },
            ...
        },
        allIds: [1, ...],
    },
}
```