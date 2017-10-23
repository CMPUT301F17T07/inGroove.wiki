# Requirement details

## Use Case: Add a new habit #
User Stories:  US 01.01.01, US 01.02.01, US 01.06.01
* Goal:  Add a new habit.
* Trigger:  User opens the app
* Precondition:  User knows what habit they want to add.
* Postcondition:  A new habit is scheduled.
* Basic Flow:  
    1. Main screen displays the user’s habits.
    2. User decides to add a new habit
    3. System prompts for the habit title and what date(s) the habit should be done on.
    4. User inputs habit information and saves.
    5. The user is brought back to the main screen.
* Exceptions:    
4 - No habit information is provided.  
4.1 - User doesn’t leave the add screen until information is given.  
4.2 - A cancel option is given so the user can return without saving.  
4 - Title or Reason is longer than 20 characters  
4.3 - Cutoff string at 20 characters.  
4.4 - Warn the user the string is too large.  
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.


## Use Case: View habit details #
User Stories:  US 01.03.01
* Goal:  View an existing habit.
* Trigger:  User opens the app
* Precondition:  User knows what habit they want to view.
* Postcondition:  The user will see the habit they want to see.
* Basic Flow:  
    1. User opens app and is brought to the main screen.
    2. Main screen displays the user’s habits.
    3. The user chooses the habit they want to view by tapping it.
    4. The screen changes to display the habit and its info, such as dates and times.  The user is given an option to 
       return to the main screen.

## Use Case: Edit habit details #
User Stories:  US 01.04.01
* Goal:  Edit an existing habit.
* Trigger:  User opens the app
* Precondition:  User knows what habit they want to edit.
* Postcondition:  A habit will have its fields changed.
* Basic Flow:  
    1. User opens app and is brought to the main screen.
    2. Main screen displays the user’s habits.
    3. The user chooses the habit they want to view by tapping it.
    4. The system gives the user the option to return to the main menu or edit the habit.
    5. The user taps on the edit button
    6. The information in the habit is displayed and can be edited by the user through prompts.
    7. The user edits the fields they want.  The screen will have a save-and-return option.
    8. The user taps the save button and is brought back to the view-habit screen.
* Exceptions:  
7 - The user empties a field such as dates or title.  
7.1 - User can’t leave the edit screen until information is given.  
7.2 - A cancel option is given so the user can return without saving.
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.

## Use Case: Delete a habit #
User Stories:  US 01.05.01
* Goal:  Remove an existing habit.
* Trigger:  User opens the app
* Precondition:  User knows what habit they want to delete.
* Postcondition:  An existing habit will be removed.
* Basic Flow:  
    1. Main screen displays the user’s habits.
    2. The user chooses the habit they want to delete by left swiping and choosing the delete option
    3. The habit is deleted and the user is brought back to the main screen.
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.

## Use Case: See today’s habits #
User Stories:  US 01.07.01
* Goal:  View the current day’s habits.
* Trigger:  User opens the app
* Precondition:  The user wants to see today’s habits
* Postcondition:  The current dates habits are displayed
* Basic Flow:  
    1. Main screen displays the user’s habits. The current day's habits are highlighted first.

## Use Case: View habit statistical status #
User Stories:  US 01.08.01
* Goal:  View a habit's statistics.
* Trigger:  User opens the app
* Precondition:  User knows what habit statistic they want to view.
* Postcondition:  The habit statistics are displayed.
* Basic Flow:  
    1. Main screen displays the user’s habits.
    2. The user chooses the habit they want to view.
    3. The screen changes to display the habit.  The user is given the option to view the habits statistics.
    4. The user chooses to see the habit statistics.
    5. A new screen shows the user how many times they’ve done the habit and how often they’ve missed.  Other visuals 
       are given to track the statistics.
    6. The user is given the option to return to the habit detail screen.

## Use Case: View Profile #
User Stories: US 03.01.01
* Goal: View your own profile.
* Trigger: User selects the “-you”option from navigation drawer 
* Precondition: The user wants to view their own profile.
* Postcondition: The user’s profile is displayed.
* Basic Flow:
    1. Main screen displays user’s habits
    2. User selects the navigation drawer
    3. The navigation drawer is displayed on the screen
    4. The user selects the “-you” option 
    5. The screen displays the user’s profile , the user is given the option to return to the main screen through the navigation drawer

## Use Case: View Follower #
User Stories - US 03.01.01
* Goal: View a different user’s profile. 
* Trigger: User clicks on a habit of the person they want to view. 
* Precondition: The user follows people and is viewing the habits of the people they follow.
* Postcondition: A different user’s profile is displayed. 
* Basic Flow:
    1. User clicks on a habit event of another user 
    2. The screen displays the other user’s profile
    3. The user can go back to the habits of people they follow by pressing the back button

## Use Case: View Followed Habits #
* User Stories - US 05.03.01
* Goal: User wants to view the habit history of the people they follow.
* Trigger: User selects “-followers” from navigation drawer. 
* Precondition: User has people who they follow.
* Postcondition: The habit history of the followed users is displayed.
* Basic Flow:
    1. Main screen displays user’s habits
    2. User selects the navigation drawer
    3. The navigation drawer is displayed on the screen
    4. The user selects the “-followers” option 
    5. The screen displays a list of habits from the people they are following, alongside their own, sorted in chronological order from newest to  oldest 
    6. The user can go back by selecting a new option from the navigation drawer
* Exceptions:   
    5 - If the the user does not follow anyone, only their own habits will  be displayed  

## Use Case: View Map of Recent Followed Habit Events #
* User Story - US 06.03.01
* Goal: To view a map that highlights recent habit events of people the user is following.
* Trigger: The user selects the map option
* Precondition: The user wants to view the map.
* Postcondition: A map showing recent habits of people the users following.
* Basic Flow:
    1. From the main menu the user selects the map option
    2. The map displays the user’s habit events.
    3. The users selects the Followed option
    4. The map displays the recent followed habit events.

## Use Case: Follow Someone #
* User Stories - 05.01.01
* Goal: Follow another user. 
* Trigger: User selects the “Find People” options from the navigation drawer. 
* Precondition:The user wants to follow someone.
* Postcondition: The user is follow a new person(s). 
* Basic Flow:
    1. Main screen displays user’s habits
    2. User selects the navigation drawer
    3. The navigation drawer is displayed on the screen
    4. The user selects the “Find People” option 
    5. The screen displays the Follow view, and the user is prompted to search for other users in a search bar
    6. The user searches by some keyword(s) of their choice
    7. The screen displays the search results
    8. The user can request to follow users by clicking the plus button beside the displayed user name
    9. The user can go back by selecting a new option from the navigation drawer, or re-select the search bar to enter new a keyword(s) to search by
* Exceptions:  
    7 - If there are no results from whatever the user entered, a message asking the user to try searching with a different keyword(s)
 
## Use Case: Approve Follow requests #  
* User Stories - US 05.02.01  
* Goal: User Approves a follow request  
* Trigger: a follow request is made by another User  
* Precondition: another User has requested to follow you  
* Postcondition: The User is being followed by the other User  
* Basic Flow:  
  1. The app notifies the User that they have a follow request  
  2. The User opens the app  
  3. The User selects the follow request  
  4. The app prompts the User to approve or reject the follow request  
  5. The User approves the follow request  
  6. The app adds the other User to the Users Followers 
* Alternate flow:  
    1. If the internet is unavailable to save the approval, the system will cache the approval until the internet becomes available again. 

## Use Case: Reject Follow requests #  
* User Stories 
* Goal: User Reject a follow request  
* Trigger: a follow request is made by another User  
* Precondition: another User has requested to follow you  
* Postcondition: The User is not being followed by the other User  
* Basic Flow:  
  1. The app notifies the User that they have a follow request  
  2. The User opens the app  
  3. The User selects the follow request  
  4. The app prompts the User to approve or reject the follow request  
  5. The User rejects the follow request  
  6. The app adds the other User to the Users Followers
* Alternate flow:  
    1. If the internet is unavailable to save the approval, the system will cache the approval until the internet becomes available again.

## Use Case: Add Habit Event #
User Stories: US 02.01.01, US 02.03.01, US 02.02.01, US 06.01.01 
* Goal: Log event for habit, add details such as picture, location… etc.
* Trigger: User selects habit they have completed
* Precondition: User knows details of habit they have completed
* Postcondition: Habit event will display in user history 
* Basic Flow:  
  1. User clicks on habit from main habit display
  2. App display details of that habit
  3. User selects Log habit event button 
  4. App displays template for user to input information about habit event
  5. User enters details optional details: 20 character comment, picture, and/or location and clicks save
  6. App displays the details of the current habit again
* Exceptions:      
  5 - User tries to enter more than 20 characters  
     5.1 -  App updates character count to zero, and shows toast informing user of the character limit -- none of the entered characters display
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.

## Use Case: View Habit Event #
User Stories: US 02.04.01
* Goal: View habit events 
* Trigger: User selects past tab
* Precondition: User knows which habit event they want to view
* Postcondition: User will be able to see details of habit event
* Basic Flow:
  1. App displays habit events that have been added
  2. User scrolls and selects habit event they want to view
  3. App displays details of that habit event

## Use Case: Edit Habit Event #
User Stories: US 02.05.01
* Goal: Edit habit events 
* Trigger: User hits edit button
* Precondition: App showing habit event
* Postcondition: Habit event is updated
* Basic Flow:
  1. User presses the edit button
  2. App makes the Habit event fields editable
  3. User edits the Habit Event fields 
  4. User presses the done button
  5. App goes back to showing the habit event
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.

## Use Case: Delete Habit Event #
User Stories: US 02.06.01  
* Goal: Delete a Habit Event  
* Trigger: User presses the Habit delete button  
* Precondition: The app is showing the Habit Event to be deleted  
* Postcondition: The Habit Event is deleted  
* Basic Flow:  
  1. The app is showing the Habit Event  
  2. The User presses the delete button  
  3. The app deletes the Habit Event  
* Alternate flow:  
    1. If the internet is unavailable to save changes, the system will cache the changes until the internet becomes available again.


## Use Case: View Habit History #
User Stories: US 04.01.01
* Goal: View your habit history, including not completed habits
* Trigger: User launches the app
* Precondition: User has made habits before
* Postcondition: User can successfully scroll through their past habits
* Basic Flow:  
  1. User launches app
  2. App displays upcoming habits by default
  3. User selects History tab at top
  4. App displays scrollable list of past habits 

## Use Case: Search Habit History #
User Stories: US 04.02.01, US 04.03.01
* Goal: User wants to filter their habit history based on keywords
* Trigger: User launches app
* Precondition: User must have created habits already
* Postcondition: User can successfully view habits that contain entered key words
* Basic Flow:  
  1. User launches app
  2. App displays upcoming habits by default
  3. User selects History tab at top
  4. App displays scrollable list of past habits 
  5. User selects magnifying glass icon from app bar
  6. App displays search bar in place of app name and keyboard for user to enter their query
  7. User types in words such as habit types or words that may be contained in comments, once finished user hits search on 
     keyboard
  8. App displays habits that match the given criteria in scrollable list
* Exceptions:  
  7 - User enters criteria that does not match any habit  
      7.1 - App shows empty list with message indicating no habits matching that criteria could be found

## Use Case View Map Users of Habit Events #
* User Story - US 06.02.01
* Goal: View a map with my habit history on it
* Trigger: User presses the map option
* Precondition: User wants to view map of habit events within 5km of them
* Postcondition: User is seeing map with habit events within 5km 
* Basic Flow:
    1. From the main menu the users selects the map option
    2. The map displays the user’s habit events.
    3. The user selects the me option 
    4. A map with all the user’s habit locations is displayed

## Use Case: View Habit Events Within 5km of User #
* User Story - US 06.04.01
* Goal: View User’s habit events and habit events of followed User’s occurring within 5km of User
* Trigger: User selects Map View 
* Precondition: User wants to view map of habit events within 5km of them
* Postcondition: User is seeing map with habit events within 5km 
* Basic Flow:
    1. Main screen displays user’s habits
    2. User selects the navigation drawer
    3. The navigation drawer is displayed on the screen
    4. The user selects the “Map View” option 
    5. The screen displays the Map View
    6. User selects the Distance option 
    7. Habits of the User and those they follow within 5km of the User’s location are displayed on the map 