## **Moods**

<table>
<tr>
	<td>Number</td>
	<td>1</td>
</tr>
<tr>
	<td>Name</td>
	<td>SelectEmotionalState</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Selects the desired emotional state with consistent emoticons</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to select an emotional state</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User selects to add/edit a mood</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>An emotional state will have been selected with an appropriate emoticon depicting the emotional state</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to add a mood <br>2. System displays options for emotional states that the user can select (Will include at least anger, confusion, disgust, fear, happiness, sadness, shame, surprise) <br>3. User selects desired emotional state <br>4. User confirms selection <br>5. System confirms the emotional state <br>6. System applies the emotional state to the mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User requests to edit a mood <br>2. System displays options for emotional states that the user can select (Will include at least anger, confusion, disgust, fear, happiness, sadness, shame, surprise) <br>3. User selects desired emotional state <br>4. User confirms selection <br>5. System confirms the emotional state <br>6. System applies the emotional state to the mood</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td></td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to users when adding or editing a mood <br>- Emotional states will include at least anger, confusion, disgust, fear, happiness, sadness, shame, surprise
</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>2</td>
</tr>
<tr>
	<td>Name</td>
	<td>ViewMoodDetails</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View all details of a mood </td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to view details of a mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User has chosen a mood to view</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>The selected mood will be viewed with additional details</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to view details of a mood <br>2. System fetches the mood and displays all details of the selected mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User does not have connectivity (Occurs at Step 2 in Basic Flow) <br>&emsp;- System will inform user that mood details could not be fetched</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if they are viewing their personal mood history or if they're browsing the moods of the people they follow<br>- All information related to mood should be displayed clearly and in their entirety (i.e. No cut off text or low quality images) </td>
</tr>
</table>
<br>

## **Other Details**
<table>
<tr>
	<td>Number</td>
	<td>3</td>
</tr>
<tr>
	<td>Name</td>
	<td>SetMoodMessage</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Add a message/comment to a mood</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to add/edit a message for a mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User selects to add/edit a mood <br>4. User has decided on a message to apply to the mood</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A mood message will be assigned to the selected mood</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to add a mood <br>2. System displays text field to input message <br>3. User selects text field <br>4. User enters desired message <br>5. User confirms selection <br>6. System links the message to the edited mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User requests to edit a mood <br>2. System displays text field to input message <br>3. User selects text field <br>4. User enters desired message <br>5. User confirms selection <br>6. System links the message to the edited mood</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. Message is over 20 characters or over 3 words (Occurs at Step 5 in Basic Flow and Alternate Flow) <br>&emsp;- System prompts user to shorten the message
<br>&emsp;- System does not link the message to the edited mood (Occurs at Step 6 in Basic Flow and Alternate Flow)</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to users wherever they can add or edit a mood<br>- User should be restricted to adding a message of length no more than 20 characters or 3 words</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>4</td>
</tr>
<tr>
	<td>Name</td>
	<td>AttachPhoto</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Attach a photo to a mood</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Requests to add a photo to a mood that is being edited or added</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into account <br>3. User is adding or editing a mood</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Photo is attached to a mood that the user is adding or editing</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to add a mood <br>2. User requests to attach a photo <br>3. System displays a prompt that allows the user to select a photo to attach <br>4. User selects the photo they desire and confirms selection <br>5. System verifies the photo's validity <br>6. System attaches photo to mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User requests to edit a mood <br>2. User requests to attach a photo <br>3. System displays a prompt that allows the user to select a photo to attach <br>4. User selects the photo they desire and confirms selection <br>5. System verifies the photo's validity <br>6. System attaches photo to mood</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. Storage for the photo exceeds 65536 bytes (Occurring at step 5 of Basic Flow or Alternate Flow)<br>- System asks user if they want to scale down selected photo
<br>&emsp;- If user selects yes, system scales down selected photo and attaches it to mood
<br>&emsp;- If user selects no, system prompts user to select a new photo</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to users when they are adding or editing a mood <br>- Allow user to take a picture within the add/edit mood field</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>5</td>
</tr>
<tr>
	<td>Name</td>
	<td>AddSocialSituation</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Attach a social situation to a mood</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>User requests to add a social situation to selected mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User requests to add or edit a mood <br>4. User has decided on a social situation</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Social situation is applied to the mood the user is adding or editing</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User adds a mood <br>2. System displays text box <br>3. User inputs additional information about their social situation (Ex. Alone, with John Doe, with Friends) <br>4. User finalizes their social situation <br>5. System adds social situation to the corresponding mood that was being added</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User edits a mood <br>2. User selects their social situation <br>3. User inputs additional information about their social situation (Ex. Alone, with John Doe, with Friends) <br>4. User finalizes their social situation <br>5. System adds social situation to the corresponding mood that was being edited</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td></td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to user when they add or edit a mood <br>- Has presets of social situations that the users can select from for uniformity.</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>6</td>
</tr>
<tr>
	<td>Name</td>
	<td>SetDate</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Set the date of a new or existing mood </td>
</tr>
<tr>
	<td>Triggers</td>
	<td> User selects to set the date</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User selects to add/edit a mood</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>The date for a mood has changed</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to add a mood <br>2. Systems displays field where user can enter date <br>3. User enters desired date<br>4. User confirms date<br>5. Systems attaches entered date to mood
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User selects to edit mood <br>2. System displays existing date<br>3. User adjust date value<br>4. User confirms date<br>5. Systems attaches entered date to mood</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. Users enters an invalid date value (Occurs at Step 5 in Basic and Alternate Flow)<br>&emsp;- System informs user of an invalid date entry</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to user when they add or edit a mood <br>- Set to current date when not specified by user<br>- Limits user to only enter valid dates</td>
</tr>
</table>
<br>

## **Profile**

<table>
<tr>
	<td>Number</td>
	<td>7</td>
</tr>
<tr>
	<td>Name</td>
	<td>CreateAccount</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>New User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Creates a new account for the user with a unique username</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to create an account</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on user's device</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A new account will be created for the user where the system informs the user of a successful creation and the username and associated password is stored in the database</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to create an account 
<br>2. User enters their desired unique username 
<br>3. User enters their desired password
<br>3. System informs user of a successful account creation associated with the username and password provided</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. No username has been entered (Occurs at Step 2 of Basic Flow)<br>&emsp;- System prompts user to enter a username
<br>2. The username is not unique - username already exists in database (Occurs at Step 3 of Basic Flow)<br>&emsp;- System informs user that the username is already taken and prompts them to select a different username
<br>3. No password has been entered (Occurs at Step 3 of Basic Flow) <br>&emsp;- System prompts the user to enter a password</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user when they open the app <br>- Can only be created if the user has connectivity</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>8</td>
</tr>
<tr>
	<td>Name</td>
	<td>Login</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Logs the user into the account associated with the unique username</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to login to account</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device 
<br>2. User has entered their username into the proper field
<br>3. User has entered their password into the proper field</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>User is logged into the account associated with their username and the system indicates user has successfully logged in by displaying the username, all associated information, and past actions (mood history)</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to login to their account 
<br>2. System prompts user for a username and password
<br>3. User enters username and password
<br>4. System checks database for username and associated password
<br>5. User is logged into their account, if it exists and the password is correct 
<br>6. System shows correct information related to user account</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. No username has been entered (Occurs at Step 1 of Basic Flow)<br>&emsp;- System prompts user to enter a username
<br>2. Username does not exist in the database (Occurs at Step 4 of Basic Flow) <br>&emsp;- System informs user the username does not exist in the database
<br>3. Username exists but password is incorrect (Occurs at Step 4 of Basic Flow) <br>&emsp;- System informs the user that the password is incorrect
<br>4. User can only be logged in if they have connectivity (Occurs at Step 4 of Basic Flow)<br>&emsp;- System should warn user of lack of connectivity</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user when they open the app</td>
</tr>
</table>
<br>

<table>
<tr>
	<td>Number</td>
	<td>9</td>
</tr>
<tr>
	<td>Name</td>
	<td>ViewProfile</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View details associated to user's account</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to view account details</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on user's device<br>2. User is logged into account </td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>All users related information will be displayed for the user, this includes the users name, profile picture,and mood history.</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to view profile information. <br>2. System displays profile information <br>3. Systems displays users mood history</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User is already viewing profile</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>Available to user at all times </td>
</tr>
</table>

<table>
<tr>
	<td>Number</td>
	<td>10</td>
</tr>
<tr>
	<td>Name</td>
	<td>EditProfile</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Edit and add details to user's account</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to edit profile information</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on user's device<br>2. User is logged into account<br>3. User is currently viewing profile. </td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Edited profile information should be linked to username and stored in the database</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to edit profile details<br>2. System displays existing information<br>3. User edits relevant information <br>4. User confirms changes <br>5. System stores changes.</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User does not have connectivity(Occurs at step 5)<br>&emsp;- System warns use about lack of connectivity and stores changes locally</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Permanence of changes </td>
</tr>
</table>

## **Mood History**
<table>
<tr>
	<td>Number</td>
	<td>11</td>
</tr>
<tr>
	<td>Name</td>
	<td>DisplayMoodHistory</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View mood history</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Select to see user profile</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Existing moods in the user's mood history will be viewed in their totality</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to see their mood history <br>2. System displays user mood history in reverse chronological order</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. There is no mood in the user's mood history (Occurs at Step 1 of Basic Flow)<br>&emsp;- System informs user they have no entries in their mood history</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- User will scroll to load more of their mood history</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>12</td>
</tr>
<tr>
	<td>Name</td>
	<td>FilterMoodHistory</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View a mood history that has been passed through one or more filters</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to filter mood history</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User is already viewing their mood history unfiltered</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A filtered mood history will be displayed to the user</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to filter their account's mood history <br>2. System offers to filter mood based on if they occurred in the most recent week, moods that match a particular mood, or based on matching a word in the "reason for mood" message <br>3. User selects one of these filter options and enters the needed information for the filter <br>4. System displays filtered results</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. There are no moods in the user's mood history (Occurs at Step 1 of Basic Flow)<br>&emsp;- System informs user they do not have any moods in their mood history</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- User can scroll to load more of their filtered mood history <br>- Filters should be more accurate</td>
</tr>
</table>
<br>

## **Mood Following and Sharing**
<table>
<tr>
	<td>Number</td>
	<td>13</td>
</tr>
<tr>
	<td>Name</td>
	<td>RequestFollow</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User, Another User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>User has their friend's moods appear on their mood feed</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Select to search for a user</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User has a username they would like to follow</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A request will appear on another user's request list, informing them that the original user would like to follow their mood</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to search for another user <br>2. User enters username they would like to follow <br>3. System displays matches <br>4. User selects username from list of matches <br>5. Request is sent to another user associated with the username selected</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. There are no matches for the username searched (Occurs at Step 3 of Basic Flow)<br>&emsp;- System informs user the username cannot be found <br>2. The user is has no connectivity (Occurs at Step 3 of Basic Flow)<br>&emsp;- System informs the user they have no connectivity</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- User requests should be received by another user as soon as possible <br>- User requests should not be lost if another user is not online</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>14</td>
</tr>
<tr>
	<td>Name</td>
	<td>GrantFollow</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>User can grant or deny another user’s request to follow their moods.</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Select to view requests from other users asking to follow</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User determines whether they want to accept/deny requests</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>User has responded to the follow request</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to view their follow request <br>2. System displays all unresolved follow requests sent to the user <br>3. User selects specific request to respond to <br>4. User selects response <br>5. System sends the effects of the response to the other user who requested to follow <br>6. System removes request from the list</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. The user does not have connectivity (Occurs at Step 2 of Basic Flow) <br>&emsp;- System informs the user that they have no connectivity <br>2. User has no requests (Occurs at Step 2 Basic Flow) <br>&emsp;- System informs the user they have no requests</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- User's response should be received by the other user as soon as possible <br>- If the user does not have connectivity, the response will be sent once they have connectivity again <br>- User's response should not be lost if the other user is not online</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>15</td>
</tr>
<tr>
	<td>Name</td>
	<td>DisplayMoodFollowed</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View basic outline of the most recent mood of all followed users</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>User logs into their account</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>The most recent mood of all users that this user is following should be displayed</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User logs into their account <br>2. System displays most recent mood of all users that the user is following</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User is not following anyone (Occurs at Step 2 of Basic Flow) <br>&emsp;- System informs the user they are not following anyone</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- User should be able to scroll to see more recent moods from followed users</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>16</td>
</tr>
<tr>
	<td>Name</td>
	<td>FilterMoodFollow</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View list of most recent moods of everyone the user follows after applying one or more filters</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to filter moods</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User is already viewing their followed mood list</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A filtered mood history will be displayed to the user</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to filter their mood history <br>2. Systems offer to filter mood based on if they occurred in the most recent week, moods that match a particular mood, or based on matching a word in the "reason for mood" message <br>3. User selects one of these filter options and enters the needed information for the filter <br>4. System displays filtered results</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. There are no moods in the user's mood history (Occurs at Step 1 of Basic Flow) <br>&emsp;- System informs user there are no moods in the mood history to filter</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>1. User should be able to scroll to see more of their filtered mood history <br>2. Filters should be accurate</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>17</td>
</tr>
<tr>
	<td>Name</td>
	<td>AttachCurrentLocation</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Attach a location to the user's mood</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>User requests to add current location</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on user's device <br>2. User is adding or editing a mood event <br>3. User requests to add current location</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>The current location is attached to user's mood event</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to add a mood <br>2. User requests to attach their current location to their mood <br>3. User selects location they want to add <br>4. User confirms selection <br>5. System adds location of the mood to the corresponding mood <br>6. System confirms the successful attachment of the location</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td>1. User requests to edit a mood <br>2. User requests to attach their current location to their mood <br>3. User selects location they want to add <br>4. User confirms selection <br>5. System adds location of the mood to the corresponding mood <br>6. System confirms the successful attachment of the location</td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User's device cannot find its current location (Occurs at Step 2 of Basic and Alternate Flow) <br>&emsp;- System informs the user that the current location cannot be found</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if they are adding or editing a mood</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>18</td>
</tr>
<tr>
	<td>Name</td>
	<td>AdjustMapFilters</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>View specific information that the user desires to see on the map</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>User requests to filter what they see on the map or the information that is displayed on the map</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on user's device <br>2. User is logged into their account</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A map will display mood events of filtered participants</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects the option to change the filter <br>2. User selects filters to enable and disable <br>3. User finalizes their selection <br>4. System fetches information that the user wants to filter, displaying it in its designated location with the mood and extra information selected by the user</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td></td>
</tr>
<tr>
	<td>Qualities</td>
	<td></td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>19</td>
</tr>
<tr>
	<td>Name</td>
	<td>ViewMap</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Displays a map of mood events of every participant you are following including yourself.</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request for a map</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User selects to view the map</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A map will display mood events of participants within a 5km radius of the user's current location</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects to view a map <br>2. System displays a map with the emotional states and usernames of participants within a 5km radius of the user's current location <br>3. User exits the map <br>4. Previous page is displayed</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. There are no other participants in a 5km radius of the user's current location (Occurs at Step 2 of Basic Flow) <br>&emsp;- System will inform the user that there are no other participants within a 5km radius</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if they're on their own page or browsing their timeline <br>- User can scroll to increase the view of the map</td>
</tr>
</table>
<br>

## **Offline Behaviour**
<table>
<tr>
	<td>Number</td>
	<td>20</td>
</tr>
<tr>
	<td>Name</td>
	<td>AddMood</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Adds and displays a mood in the user's mood history</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to add a mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. App is open on the user's device <br>2. User is logged into their account <br>3. User requests to add a mood <br>4. User has decided on an emotional state and any other additional details</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>A mood will be added to the user's history</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to add a mood <br>2. System displays relevant options for the user (Type of mood, Reason for mood, Social situation etc.) <br>3. User selects/enters the desired options <br>4. User confirms selection <br>5. System stores the new mood into the database <br>6. System edits user's mood history to include new mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. No emotional state is selected (Occurs at Step 5 of Basic Flow)<br>&emsp;- System should not add a new mood entry <br>&emsp;- System informs user that they need to enter a mood <br>2. User does not have connectivity (Occurs at Step 6 of Basic Flow) <br>&emsp;- System informs user they do not have connectivity <br>&emsp;- System queues the changes and applies them when connected</td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if the are on their own page or browsing their timeline <br>- Will be posted immediately if the user has connectivity <br>- The mood added will be at the top of the user's page</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>21</td>
</tr>
<tr>
	<td>Name</td>
	<td>EditMood</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Edits a mood in the user's mood history</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to edit a mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. User is logged into their account <br>2. User has navigated to their mood history <br>3. User has chosen a mood to edit</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Existing mood chosen in the user's mood history will be edited</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User selects a mood to edit <br>2. System shows existing information on the mood selected <br>3. System shows blank areas for missing information <br>4. User edits desired information <br>5. User confirms changes <br>6. System alters mood entry</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User does not have connectivity (Occurs at Step 6 of Basic Flow) <br>&emsp;- System informs user they do not have connectivity <br>&emsp;- System queues the changes and applies them when connected </td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if they are looking at mood history <br>- Will be changed immediately if the user has connectivity or changed once the user has connectivity <br>- Changes should be stored until the user has connectivity again</td>
</tr>
</table>
<br>
<table>
<tr>
	<td>Number</td>
	<td>22</td>
</tr>
<tr>
	<td>Name</td>
	<td>DeleteMood</td>
</tr>
<tr>
	<td>Participating Actors</td>
	<td>User</td>
</tr>
<tr>
	<td>Goals</td>
	<td>Delete a mood in the user's mood history</td>
</tr>
<tr>
	<td>Triggers</td>
	<td>Request to delete a mood</td>
</tr>
<tr>
	<td>Pre-Condition</td>
	<td>1. User is logged into their account <br>2. User has navigated to their mood history <br>3. User has chosen a mood to delete</td>
</tr>
<tr>
	<td>Post-Condition</td>
	<td>Existing mood chosen will be deleted from the user's mood history</td>
</tr>
<tr>
	<td>Basic Flow</td>
	<td>1. User requests to delete a mood <br>2. System deletes the mood selected from the database <br>3. System confirms the successful deletion of the mood</td>
</tr>
<tr>
	<td>Alternate Flows</td>
	<td></td>
</tr>
<tr>
	<td>Exceptions</td>
	<td>1. User does not have connectivity (Occurs at Step 2 of Basic Flow) <br>&emsp;- System informs user they do not have connectivity <br>&emsp;- System queues the changes and applies them when connected </td>
</tr></td>
</tr>
<tr>
	<td>Qualities</td>
	<td>- Available to the user if they are looking at mood history <br>- Will be deleted immediately if the user has connectivity or deleted once the user has connectivity</td>
</tr>
</table>