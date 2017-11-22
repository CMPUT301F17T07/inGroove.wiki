# WOW Factor  
The WOW-Factor for inGroove is a streak feature. This feature will tie into elastic search by allowing users to see each others' streaks.

Completing habits at their designated time(s) will add to a habit streak. A users highest streak will displayed on their profile so all their followers can see. Missing an event on your longest running habit will reset your streak but will not affect the users displayed highest streak. 

## Use Case: View your streak statistics #
User Stories:  US 01.03.01
* Goal:  View statistics about your current and longest streaks
* Trigger:  User looks at their account info
* Precondition:  User wants to see their streak statistics
* Postcondition:  The user will see their current streak and longest streak.
* Basic Flow:  
    1. User opens their account info screen.
    2. Main screen displays the user’s streak statistics, including the longest and current streak.
    3. The user sees their statistics.

## Use Case: Find users by streak statistics #
User Stories:  US 01.03.01
* Goal:  Find users having a specifically long streak
* Trigger:  User opens the follow other users screen
* Precondition:  User wants to follow users with a specific length streak
* Postcondition:  The user will have the option to see potential follows that only have a long enough streak.
* Basic Flow:  
    1. User opens the find people screen
    2. The user enters minimum streak length into the application
    3. The user enters other search info if desired and submits request
    4. The system returns users only having at minimum that longest streak
    5. For each user returned, the system displays the longest streak in an easy to see location