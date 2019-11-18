
```
{
    entities: {
        users: {
            17: {
                id: 17,
                username: "pvd909",
                email: "pvd@aa.io",
                bio: "I love riding around Germany!!"
            },

            29: {
                id: 29,
                username: "dima89",
                email: "dima@aa.io",
                bio: "Come ride in Kamchatka"
            }

            19: {
                id: 19,
                username: "yzerman19",
                email: "yzerman19@aa.io",
                savedRides: ...rides
            }
        },

        rides: {
            1: {
                id: 1,
                userId: 14,
                waypoints: ...waypoints,
                title: "Murmansk Loop",
                description: "Very cold but worth it! Northern lights are great.",
                duration: "Multiday",
                rating: 4
            },

            2: {
                id: 2,
                userId: 17,
                waypoints: ...waypoints,
                title: "Skyline Drive",
                description: "Nothing better in the area",
                duration: "Day",
                rating: 5
            },

            3: {
                id: 3,
                userId: 29,
                waypoints: ...waypoints,
                title: "Open Wyoming",
                description: "You can zoom by the cows! Not always the horses.",
                duration: "Multiday",
                rating: 5
            },

            4: {
                id: 7,
                userId: 4,
                waypoints: ...waypoints,
                title: "Mission Sprint",
                description: "Great food, but not much open space to ride.",
                duration: "Half day",
                rating: 4
            }

        },

        reviews: {
            10: {
                id: 10,
                 rideId: 20,
                 userId: 14,
                 comment: "We just LOVED the scenery!",
                 rating: 5
            },

            11: {
                id: 11,
                rideId: 14,
                userId: 15,
                comment: "I've never eaten as much as I have on this trip. Great food!",
                rating: 5
            },

            12: {
                id: 12,
                 rideId: 19,
                 userId: 12,
                 comment: "Not sure why this was even posted. Some good food, but nothing to see.",
                 rating: 2
            }

        },

    },
    errors: {
        sessionErrors: ["Incorrect username/password combination",
                        "Username cannot be blank",
                        "Email cannot be blank",
                        "Password cannot be blank",
                        "Passwords must match"
                ],
        rideErrors: ["Description cannot be blank",
                    "Must choose rating"
                ],
        reviewErrors: ["Comment cannot be blank",
                    "Must choose rating"    
                    ]
    }
}
```