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
                birthday: 08051990,
                gender: "M",
                location: 10451,
                routeIds: [1,2],
                workoutIds: [1,2]

            },
            2: {
                id: 2,
                username: "AceOfSpades",
                fname: "Cayde",
                lname: "Six",
                birthday: 03102004,
                gender: "M",
                location: 33993,
                routeIds: [3, 4],
                workoutIds: [3, 4]

            },
            3: {
                id: 3,
                username: "Ada-6",
                fname: "Henriette";
                lname: "Izanagi",
                birthday: 06301974,
                gender: "F",
                location: 10032,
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
                coordinates: "40.8389331,-73.947738",
                activity_type: "ride",
                route_type: "road"
            },
            2: {
                id: 2,
                userId: 2,
                name: "Shining Sands",
                distance: 3.45,
                time: 2801,
                elevation: 156,
                coordinates: "26.713843,-82.0626938",
                activity_type: "ride",
                route_type: "trail"
            },
            3: {
                id: 3,
                userId: 3,
                name: "Haakon Precipice",
                distance: 8.06,
                time: 1238,
                elevation: 132,
                coordinates: "27.9798319,-82.5092925",
                activity_type: "ride",
                route_type: "trail"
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
                activity_type: "cycle"
            },
            2: {
                id: 2,
                userId: 2,
                name: "Mile lap",
                distance: 1.00,
                time: 2058,
                elevation: 0,
                activity_type: "run"
            },
            3: {
                id: 3,
                userId: 3,
                name: "South Ferry Sprint",
                distance: 13.96,
                time: 10238,
                elevation: 99,
                activity_type: "cycle"
            }
        }
    },
    ui: {
        loading: true/false,
        modal: [
            "sign up", 
            "save route"
        ]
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