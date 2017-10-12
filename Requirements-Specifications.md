<h1>1.1 </h1>
Use case name               AddNewHabitType
Participating Actors        User (primary)
Goals                       User adds a new type of habit
Trigger                     User selects the Create a Habit button
Precondition                User is authenticated
Postcondition               On success, the new habit type is added to the list of habits
Basic flow
        1. User selects Create a Habit button
        2. User enters habit name 
        3. User enters a reason for the habit
        4. User selects the start date for the habit
        5. User selects the occurrence for the habit
        6. User selects Create Habit button


Use case name                ViewHabitTypeDetails
Participating Actors         User (primary)
Goals                        User views the details about a specific habit type
Trigger                      User selects a habit from the list of habits
Precondition                 User is authenticated, and user has created a habit previously
Postcondition                User views the details of the habit type
Basic flow
        1. User selects the View Habits button
        2. User selects a habit in the list
        3. App displays the habit details




Use case                     nameDeleteHabitType
Participating Actors         User (primary)
Goals                        User deletes a specific habit type
Trigger                      User selects a habit from the list of habits
Precondition                 User is authenticated, and user has created a habit previously
Postcondition                On success, the habit type is deleted from the list of habits
Basic flow
        1. User selects the View Habits button 
        2. User selects a habit in the list
        3. App displays the habit details
        4. User selects Delete Habit button


