* `Root`
    * `App`
         * `NavBar`
         * (main component)
         * `Footer`

The following, defined in `App`, routes will render components between the `NavBar` and the `Footer`.

* `/`
    * `Splash`
* `/Dashboard`
    * `/Dashboard`
    * `Activity Feed` 
    * `Stats`
* `/login`
    * `SessionForm`
* `/signup`
    * `New User Form`
* `/routes`
    * `RoutesIndex`
         * `RoutesIndexItem`
* `/routes/new`
     * `New Routes Form`
* `/routes/edit`
     * `Edit Routes Form`
* `/routes/:routeId`
     * `Route Show`
* `/workout`
    * `WorkoutIndex`
         * `WorkoutIndexItem`
* `/workout/new`
     * `New Workout Form`
* `/workout/edit`
     * `Edit Workout Form`
* `/workout/:workoutId`
     * `Workout Show`
* `/athlete/`
     * `AthleteSearchComponent`
* `/athlete/:userId`
     * `AthleteProfileComponent`
