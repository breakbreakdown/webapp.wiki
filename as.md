Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| userID | String | The user ID retrieved on login |
| userObject | Object | Object containing user information and the users calendar |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
|   |   |   |   |
|   |   |   |   |
|   |   |   |   |

Inputs

| **Name** | **Description** |
| --- | --- |
|   |   |
|   |   |

Outputs

| **Name** | **Description** |
| --- | --- |
|   |   |
|   |   |

# Overall

- **Icons** : Material Design Icons
- **Forms &amp; Checkboxes** : Materialize
- **Chart** : VictoryPi
- **Database** : Firebase
- **Calendar** : Google Calendar API

# SignUp

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| validateEmail() | Email (String) | Boolean | Check if email is valid. If valid return true, if not return false |
| matchPassword() | Password (String) Password (String) | Boolean | Check if passwords match. If match return true, if not return false |
| callGoogle() | Google email (String) | Boolean | Sign into Google account, return true if sign-in was successful, return false if sign in failed |
| validPassword() | Password (String) | Boolean | Check if password is valid, if valid return true, if false return false |
| onClickSignUp() |   |   | Checks that all fields are valid before pushing to firebase. If not valid display error message associated with the invalid field (Invalid password, invalid email, passwords don&#39;t match ect) |
| onClickSIgnIn() |   |   | Go to sign in page |

#



#

# SignIn

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| onClickSignIn() | Email (String)Password (String) | User ID (String) | Sign in button clickedVerify email and password with firebaseIf the password and email combo doesn&#39;t work display error message &quot;Invalid email or password&quot; |
| onClickSignUp() |   |   | Go to sign up page |

Outputs

| **Name** | **Description** |
| --- | --- |
| UserID | Stores UserID as global variable |

# ToolBar

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| initToolBar() |   |   | Pulls user&#39;s name, date, time from User objectLoad data into home&#39;s header |
| onClickSettings() |   |   | Unhide settings popup |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject | Pulls user object from global variable |

# GetUserData

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| userCalendar | HashMap&lt;K,V&gt; | HashMap stores all of the day objects as values and dates as keys |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| pullCalendar() | User ID (string) | User (Object) | Gets user&#39;s schedule from Google Calendar for the current date, stores the userObject as a global variable |
| pushCalendar() |   |   | Push user&#39;s schedule to Google first then to firebase |
| checkChanges() |   |   | Compares Firebase DB to Google&#39;s DBIf different, update stored calendar |

Inputs

| **Name** | **Description** |
| --- | --- |
| userID | Pulls userID from global variable |

Outputs

| **Name** | **Description** |
| --- | --- |
| userObject | Stores the user object gotten in pullCalendar as a global variable |

# Graph

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| calcCirclePercent() |   | [Double] | Calculates the percentage of each event that takes up the day based on each event&#39;s duration fieldRound percentages up to one decimal point |
| genFreeTimeCnt() |   |   | Generates free time counter display with the label on top of a hh:mm:ss counter |
| calcFreeTime() |   |   | Calculate how much free time is left in the daySum up total duration of all events for the day and subtract that number from the time left in the day |
| getTimeLeftCnt() |   |   | Generates time left in the day counter display with label on top of a hh:mm:ss counterSubtract current time from midnight to get number of hours left. |
| renderGraph() | [Double] |   | Use VictoryPi module to create graphLoops through all events for the day and creates a slice in the chart for each event. Takes in percent calculated in calcCirclePercent(). |
| onClickSection() | Event |   | Opens the event details popup for the clicked eventPasses in the clicked event&#39;s data to the event details popup to populate the fields |
| onHoverSection() | Event |   | Calls EventHover to generate and display an event summary popupCalled when the user&#39;s cursor hovers over a section of the graph |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject.calendar | Pulls the event data for the current day on the user&#39;s calendar |

Outputs

| **Name** | **Description** |
| --- | --- |
| EventDetails | Passes the data for the selected event to the EventDetails popup |
| EventHover | Passes the selected event&#39;s title and duration to EventHover to generate |



# EventHover

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| displaySummary() | Event |   | Pulls name and duration from event object and displays it in a bordered box. Border will have the same rgb as assigned to the event color property.. |

Inputs

| **Name** | **Description** |
| --- | --- |
| User.calendar | Pulls title and duration fields from the selected event from the user&#39;s calendar |

# Checklist

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| componentDidMount() |   |   | Import getUserData.js |
| initLayout() |   |   | Loops through the user&#39;s events for the day and creates a list item for each event using Materialize forms/checkboxes. Pulls eventTitle from each event to display as the text for each list item. |
| onClickComplete() |   |   | Moves selected event to bottom of listChange color of event name to greyCheckmark in event&#39;s checkboxMark as completed event on Firebase |
| onClickEvent() | Event |   | Unhides event details popup with the clicked event&#39;s data |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject.calendar | Pulls event array for the current day from the user&#39;s calendar used to populate the checklist |

Outputs

| **Name** | **Description** |
| --- | --- |
| EventDetails | Passes in event details of the clicked event to display on the event details popup |

# AddEventButton

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| onClickAdd() |   |   | Opens add event popup |



# AddEventPopup

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| onClickColor() |   |   | Unhide color palette |
| onClickCancel() |   |   | Hides Add Event popup |
| onAddEvent() |   |   | Push to Google Calendar and Firebase, Must push to google Calendar first, then pull event ID generated by google, attach that ID to event and push to Firebase |

# ColorPalette

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| Colors | [String] | Array of color id strings for color palette |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| renderPalette() | Colors |   | Unhides a color palette popupLoops through Colors array and creates a box for each color filled with that color in a 4 by 4 grid |
| onClickColor() |   | String | Sends color string to AddEventHides color palette popup |
| onClickClose() |   |   | Hides color palette popup |

Outputs

| **Name** | **Description** |
| --- | --- |
| AddEvent | Passes color id string for the box selected by the user in the color palette |
| EventDetailsEdit | Passes color id string for the box selected by the user in the color palette |

# EventDetails

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| Event | Event | Event object passed in from click |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| renderDetails() | Event | EventID | Pulls all parameters from the Event object to populate fields in the form.Renders uneditable form pre-filled with event details data |
| onClickDelete() |   |   | Deletes key from database and Google Calendar. Refreshes list and graph |
| onClickEdit() |   |   | Hides detail buttonsShows edit buttonMakes color and all forms editable |
| onClickCancel() |   |   | Hides edit buttonShows detail buttonsMakes all forms uneditable |
| onClickColor() |   |   | Unhides color palette |
| onClickClose() |   |   | Hide event details popup |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject.EventID | Grabs user&#39;s eventID from userObject |



# EventDetailsEdit

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| Event | Event | Event object passed in from click |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| renderDetails() | Event | EventID | Pulls all parameters from the Event object to populate fields in the form.Renders editable form pre-filled with event details data |
| onClickDelete() |   |   | Renders key from database and Google Calendar. Refreshes list and graph |
| onClickCancel() |   |   | Hides edit buttonShows detail buttonsMakes all forms uneditable |
| onClickSave() |   |   | Pushes form changes to Google Calendar and Firebase |
| onClickColor() |   |   | Unhides color palette |
| onClickClose() |   |   | Hide popup |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject.EventID | Grabs user&#39;s eventID from userObject |

Outputs

| **Name** | **Description** |
| --- | --- |
| userObject.EventID.onClickSave() | Pushes form changes to Google Calendar |

# Settings

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| onClickCancel() |   |   | Closes the settings form |
| onClickEdit() |   |   | Opens SettingsEdit |
| renderSettings() |   |   | Displays the user settings pulling information from the global variable |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject | Receives User object from global variable |



#

# SettingsEdit

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| onClickCancel() |   |   | Changes email in Email/Google Account field back to current saved email in database |
| onClickSave() |   |   | Closes form. \*Data will already be updated through onClickConfirm()\* |
| onClickConfirm() |   |   | Checks if current password field matches the current password of the user. If not show error under that field saying &quot;Wrong Password&quot;. Checks if New Password and Confirm New Password field matches each other. If not, show error under Confirm New Password Field that says &quot;Passwords do not match&quot;. Re-verify Google account  |

Inputs

| **Name** | **Description** |
| --- | --- |
| userObject | Receives User object from global variable |

Outputs

| **Name** | **Description** |
| --- | --- |
| userObject | Updates the user object |

# Event

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| eventId | string | Generated by Google |
| title | string | Name of the event |
| date | datetime | Date event will take place |
| start | datetime | Start time of the eventFormat: |
| end | datetime | End time of the eventFormat: |
| duration | double | Duration of the event, either submitted by user or calculated from start/end timeFormat: |
| recurring | boolean |   |
| recurringFrequency | int |   |
| color | string | Color assigned to event |
| location | string |   |
| notes | string |   |

Functionality

| **Name** | **Parameters** | **Return** | **Behavior** |
| --- | --- | --- | --- |
| calcDuration() |   | double |   |
|   |   |   |   |



# User

Properties

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| firstName | string | User&#39;s first name |
| lastName | string | User&#39;s last name |
| gmail | string | User&#39;s gmail account that is connected to their Google Calendar |
| calendar | hashmap | Key: dateValue: array of event objects |