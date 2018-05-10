**Sign-in/Sign-Up**

1. Check if firebase is working
  - Automated test
  - Have application try and retrieve verification status from firebase
    - Success
      - Print &quot;Firebase Active&quot; in console
    - Fail
      - Print fail error in console with more information
      - Display error message to user
2. Check if user exists
  - Automated test
  - Send email address to firebase and confirm that it has already been added
    - Success
      - Print &quot;User does exist&quot; in console
    - Fail
      - Print &quot;User does not exist&quot; in console
      - Display error message to user saying &quot;Invalid email&quot;
3. Check if User can only login with valid Email &amp; Password
  - Automated test
  - Send email address and password to firebase and confirm that incorrect logins do not work and valid logins do work
    - Success
      - Print &quot;Login testing passed&quot; in console
    - Fail
      - Print &quot;Login testing failed&quot; in console
4. Check if User contains all data needed
  - Automated test
  - Have a test that traverses the attributes in User and see if they are not empty or null
    - Success
      - Inform tester that the User object is valid
    - Fail
      - Display what attributes are empty or null
5. Check if new user&#39;s information is retrieved in Settings
  - Manual Test
  - Check homepage and see if the new user&#39;s events line up correctly and see if the ToolBar has changed for the new user.
    - Success
      - Good job, do nothing
    - Fail
      - See why the new user was not added, check Firebase to see if the new user&#39;s information is stored on the database
6. Check if ToolBar loads correctly
  - Manual test
  - Verify that everytime new user logs in, the Toolbar should display their information
    - Success
      - Do nothing, good job
    - Fail
      - Go back and see if User object has all the data needed, trace back and see where the data did not get transferred

**Event/Event Detail/Event Edit**

1. Check if the Event grabbed is the correct Event from Google Calendar
  - Manual Test
  - Select an event on the Checklist and see if it matches with the user&#39;s Google Calendar Event
    - Success
      - Check Graph to make sure it matches
        - Success
          - Do nothing, good job
    - Fail
      - Go back and see if User Object Event is grabbed correctly and see where the data did not get transferred
  - Select an event on the Graph and see if it matches with the user&#39;s Google Calendar Event
    - Success
      - Check Checklist to make sure it matches
        - Success
          - Do nothing, good job
    - Fail
      - Go back and see if User Object Event is grabbed correctly and see where the data did not get transferred
2. Check if the Event detail changes in Google Calendar once you edited the Event
  - Manual Test
  - Select a Event and edit it&#39;s information and confirm it&#39;s edit and then check on the Google Calendar if it matches the new information.
    - After confirming edit, select Graph for the Event to verify the new information was saved.
    - After confirming edit, select Checklist for the Event to verify the new information was saved.
    - Success
      - Check Graph and CheckList to make sure it matches
        - Success
          - Do nothing, good job
    - Fail
      - Check if the Event edit changed the User Object Event, if not, make sure to push the changes to User Object Event

**Checklist**

1. Check if checked list items are moved to the end, have a checked box and have greyed-out text
  - Manual test
  - Check off a list item and see if visual changes are made, print the variable for whether a box is checked when it is clicked
    - Success
      - Do nothing
    - Fail
      - Check if Materialize API to make sure forms are implemented correctly if box doesn&#39;t check
      - If variable doesn&#39;t match whether box is checked, fix variable to change accordingly
2. Check if checked list items are removed from the graph
  - Manual test
  - Print calendar array when list item is checked off to see if it is removed from the array
    - Success
      - Do nothing
    - Fail
      - Make sure the Checklist and Graph are correctly linked to the same temp User calendar item
      - Make sure Graph is updating when changes to array are made

**Add Event Button**

1. Check if clicking the Add Event button on the homepage opens the Add Event Popup

  - Manual test
  - Print &quot;add event clicked&quot; to console to make sure button works when clicked, see if button unhides Add Event Popup
    - Success
      - Do nothing
    - Fail
      - Check if correct function is called to unhide popup when button clicked
      - Check initial opacity and opacity changes in the function called to show the Add Event Popup

**Add Event Popup**

1. Check if the Event detail changes in Google Calendar once you add the Event
  - Manual Test
  - Add an event and then check on the Google Calendar if it matches the new information
    - Success
      - Check if event was added to Graph and Checklist to verify event was added correctly
        - Success
          - Do nothing
    - Fail
      - Print &quot;event added&quot; when submit button is clicked to make sure button is working
      - Check if adding event changed the User Object Event, if not, make sure to push the changes to User Object Event
2. Check that attempting to add event with insufficient information doesn&#39;t work
  - Manual test
  - Add an event without the required information filled in and check if text appears notifying the user which fields still need to be filled in.
    - Success
      - Do nothing
    - Fail
      - Check if User Object Event was changed with incorrect event information, if so, remove it
      - Make sure submit button doesn&#39;t work if fields aren&#39;t filled in

**Color Palette**

1. Check if all the correct colors load
  - Manual test
  - Compare colors in palette to the colors in wireframes to make sure the correct colors are added
    - Success
      - Do nothing
    - Fail
      - Change the colors in the color array to match the color codes in the wireframe/requirements spec
2. Check if selecting a color from the color palette changes the color of the event
  - Manual test
  - Print selected color string and see if the selected color changes when the popup is closed, check on Google Calendar to see if the color matches the selected color string
    - Success
      - Do nothing
    - Fail
      - Make sure the selected color string changes and matches the clicked color when different colors are clicked

**Graph**

1. Check if free time counter accurately counts down based on the duration of the events a user has inputted
  - Manual Test
    - Check if different time zones are correctly taken into account for
    - Add and remove events to see if the counter changes
    - Success
      - Do nothing
    - Fail
      - Check if math is correct in the free time function
      - Check if pulling the correct variables (total duration, time zone)
  - Automatic Test
    - Use premade user objects inputted into our free time function to assert if the output is as expected.
    - Success
      - Do nothing
    - Fail
      - Check if theres errors in the user object
      - Check if we&#39;re pulling the right variables from the user object
2. Check if time left in the day is accurately depicted.
  - Manual Test
    - Change time zones to see if time left in the day is changed accordingly.
    - Success
      - Do nothing
    - Fail
      - Check if time zone for users are properly set when changed
  - Automatic Test
    - Use preset user objects with timezones set to see if time left in the day is same as expected
    - Success
      - Do nothing
    - Fail
      - Check if time zone for users are properly set when changed
3. Check if colors of the sections in the graph match their assigned colors
  - Manual Test
    - Edit the events and change their color. Make sure the graph section changes whenever the color is changed.
    - Success
      - Do nothing
    - Fail
      - Check what rgb the section is using
      - Check if it&#39;s getting that rgb from a different event
      - **●●** Fix where the section gets it&#39;s rgb from
4. Check if size of sections accurately represent the duration of the events
  - Manual Test
    - Create an event and edit the duration. Make sure the section changes size correctly
    - Success
      - Do nothing
    - Fail
      - Check if duration is taken into account when creating sections in the function
      - Check if victoryPi is imported correctly
  - Add more events and make sure all the events are correctly proportioned.
    - Test varying lengths of durations and see if the sections visually change.
5. Check if scheduled events duration are correctly calculated and the sections represent it correctly
  - Manual Test
    - Add scheduled events to a test user. Checks if the duration is calculated correctly and the size of the section is correct.
    - Success
      - Do nothing
    - Fail
      - Check the add event function and make sure it&#39;s storing the duration correctly
      - Check the renderGraph function and make sure its pulling the right data (duration)

**Event Hovor**

1. Check if hovor screen shows up when hovoring over an event section
  - Manual Test
    - Hovor mouse over section and make sure the popup shows.
    - Success
      - Do nothing
    - Fail
      - Check the event section and see if there is an onHovor assigned to it
      - Check if the onHovor correctly renders the popup
2. Make sure the color of the popup corresponds to the assigned color of the event
  - Manual Test
    - Hovor mouse over section and see if the color matches
    - Success
      - Do nothing
    - Fail
      - Check the renderPopup and see where it&#39;s getting it&#39;s assigned color
3. Make sure the data of the events are correct (title and description)
  - Manual Test
    - Hovor mouse over section and see if text matches expected text.
    - Success
      - Do nothing
    - Fail
      - Check if the renderPopup is pulling the correct variables (title and description) from the event object

