# Sample State for Esforza (Strava Clone)

```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "BadJuju",
                fname: "Toland",
                lname: "Shattered",
                routeIds: [1,2],
                workoutIds: [1,2]

            },
            2: {
                id: 2,
                username: "AceOfSpades",
                fname: "Cayde",
                lname: "Six",
                routeIds: [3, 4],
                workoutIds: [3, 4]

            },
            3: {
                id: 3,
                username: "Ada-6",
                fname: "Henriette";
                lname: "Izanagi",
                routeIds: [5, 6],
                workoutIds: [5, 6]

            }
        },
        routes: {
            1: {
                id: 1,
                userId: 1,
                name: "Infinite Descent",
                distance: 1.75,
                time: 1111,
                elevation: 0,
                type: "cycle"
            },
            2: {
                id: 2,
                userId: 2,
                name: "Shining Sands",
                distance: 3.45,
                time: 2801,
                elevation: 156,
                type: "cycle"
            },
            3: {
                id: 3,
                userId: 3,
                name: "Haakon Precipice",
                distance: 8.06,
                time: 1238,
                elevation: 132,
                type: "run"
            }
        },
        workouts: {
            1: {
                id: 1,
                userId: 1,
                name: "Lap Around Island",
                distance: 20.75,
                time: 7060,
                elevation: 256,
                type: "cycle"
            },
            2: {
                id: 2,
                userId: 2,
                name: "Mile lap",
                distance: 1.00,
                time: 2058,
                elevation: 0,
                type: "run"
            },
            3: {
                id: 3,
                userId: 3,
                name: "South Ferry Sprint",
                distance: 13.96,
                time: 10238,
                elevation: 99,
                type: "cycle"
            }
        }
    },
    ui: {
        loading: true/false,
        modal: "sign up"
    },
    errors: {
        session: [
            "The username or password did not match.Please try again.",
            "Your password must be at least 8 characters long"
        ],
        routes: [
            "Route name cannot be blank",
        ],
        workouts: [
            "Name cannot be blank"
        ]
    },
    session: {
        currentUserId: 2
    }
}