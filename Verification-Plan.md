# Verification Plan

### Home Page

- **Tell the user what the website can do**
    - Verify that the text renders as part of Regular Manual Testing (detailed below)
- **Provide a clear button to creating an event**
    - Verify that the button displays as part of Regular Manual Testing

### Create Event Page
- **Users must be able to type a name (string format of length max 50 characters) for the event**
    - Verify that the character limit is enforced by automatically testing that the endpoint fails with a name > 50 characters.
    - Verify that the user cannot enter more than 50 characters as part of Regular Manual Testing.

- **Users must be able to select a closing date (MM/DD/YYYY) & time when the meeting time & place will be decided**
   - Verify that calendar renders and is interactable as part of Regular Manual Testing

- **Users can select a general location (street address string) by searching on a map**
    - Verify that map renders as part of Regular Manual Testing
    - **Users are told that a meeting will be found within a mile of their location**
        - Verify that text renders as part of Regular Manual Testing
- **Users must be able to set the duration of the meeting**
    - Verify that duration input renders as part of Regular Manual Testing
    - **These intervals should be in 30 minute increments**
        - Verify through automated test that endpoint fails when duration not a multiple of 30
- **Entering a meeting name, closing date & time, a general location, and a meeting duration should be mandatory for confirming the event and proceeding forward in the process**
    - Verify that the form does not submit and also notifies the user when something is missing from the create event user inputs as part of Weekly Manual Testing
- **There should be a button to confirm creating an event**
    - Verify that the button press serves to check if the inputs are all valid and if the inputs are all there. If all these requirements are met then we must verify that the event creation submits data to the server. Manual test of the button press should prompt a server response with the correct data. Tested manually as part of Regular Manual Testing
- **Created event must be persisted with a unique ID**
    - Verify that the user can return to their event through a unique URL identification. Test this on different devices after event creation in order to confirm that this works correctly. Tested manually as part of Weekly Manual Testing.
- **Page must include Schedule and Location Attribute modules for the meeting being created**
    - Verify that these modules display on event creation page, part of Regular Manual Testing
- **After submission, the user must be presented with the Send Invites pop-up**
    - Verify that a pop-up window displays upon button press, part of Regular Manual Testing

### Schedule module
- **Users should be informed of which meeting they are filling out a form for, through text at the top of the page with the meeting name**
    - Verify the text of meeting being responded to is rendered at the top of the page, part of Regular Manual Testing
- **Users should also be informed of where the general location of the meeting is**
    - Verify the text of general location of meeting being responded to is rendered, part of Regular Manual Testing
- **Users must be able to view an abstract calendar week (no concrete dates, just weekday names) that has clearly selectable times**
    - Verify that the calendar renders and is interactable as part of Regular Manual Testing
- **Users must be able to toggle availability on times and days down to the half hour**
    - Verify that the calendar has clickable timeframes in each date as part of Regular Manual Testing
- **Users must be able to enter their name & email which will be associated with their schedule**
    - Verify that the text entry fields work on form submit and then check that the name displays on the meeting page. Tested manually as part of Regular Manual Testing. As part of Weekly Manual Testing, check the database to verify that the name and email are associated with the schedule.
- **Entering a name and email is mandatory for proceeding forward**
    - Verify via automated test that endpoint fails without name
    - Verify via automated test that endpoint fails without email

### Location Attribute module
- **Users must be able to select zero or more attributes they desire from their meeting location from the following list: Wi-Fi, Privacy, Quiet Noise Levels, Access to Food & Drink**
    - Verify that these form elements render and are selectable as part of Regular Manual Testing
    - Verify via automated testing that endpoint saves the passed location attributes

### Send Invites pop-up
- **The user must be presented an optional field to enter up to 10 email addresses**
    - **These email addresses must be sent an automated email containing a link to the Meeting page for this meeting**
        - Verify via automated test that the email function is called with the correct email template and list of email addresses
- **The user must be allowed to skip entering email addresses if they wish to share the invite link manually**
    - Verify via automated test that the server responds to the invite link

### Meeting Page
- **Users must be able to see the list of names of people who have entered their schedules into this meeting invitation**
    - Verify via automated test that a meeting endpoint (that contains schedules) includes the names of the people who have schedules
- **If the initial creator of the event inputs a list of emails to send automated invites, the list of email addresses who have not entered their schedules should also be displayed**
    - Verify that email list renders as part of Regular Manual Testing
- **Once the meeting's close-out time has passed, this page must display the meetup time and location**
    - Verify via automated test that after close-out time, the correct template is used
- **Users must be able to click a button to go to the Respond page**
    - Verify button behavior as part of Regular Manual Testing

### Respond page

- **User must be able to enter their name and email**
- **Name and email should be required to submit**
    - Verify via automated test that endpoint fails without name
    - Verify via automated test that endpoint fails without email
- **Page should include the Schedule and Location Attribute modules**
    - Verify that these modules render as part of Regular Manual Testing

## Functional Requirements

### User Identification
- **Users will be uniquely identified by their email address**
    - Verify via automated test that a second user with the same email cannot be created
- **If someone fills out a meeting form under an email that already exists for that meeting, the schedule and location preferences will overwrite the old data**
    - Verify via automated test that a second schedule with the same email for a different meeting does not overwrite the first
    - Verify via automated test that a second schedule with the same email for the same meeting overwrites the first

### Time Selection Algorithm
- **The time selection algorithm searches first for times with the specified duration that all respondents have free**
    - Verify via automated test that with a set of schedules with only one overlap, the time selection algorithm selects that overlap
    - **If multiple of these are found, those with a higher amount of free time around them in people's schedules are prioritized.**
        - Verify via automated test that a set of schedules with a 2.5-hour overlap (looking for a 30 minute meeting) results in the time right in the middle (1 hour in)
    - **In the case of a "tie," a time is selected randomly**
- **If no times are found with 100% overlap, the algorithm searches for times with the highest overlap**
    - Verify that a set of schedules with no total overlaps but one 2/3 overlap results in the 2/3 overlap time
    - **The same prioritization and tie-breaking is used for these times as well**
        - Verify that a set of schedules with no total overlaps but one 2.5-hour 2/3 overlap (duration=30) results in the time right in the middle (1 hour in)

### Location Selection Algorithm
- **The algorithm starts by tabulating the responses for each attribute, determining the most important preferences to the group by the highest percentage of respondents who checked that attribute**
  - Verify via automated test that given a list of responses, function returns attributes most commonly requested
- **The algorithm uses a hardcoded mapping to go from desired preferences to a category of location, e.g. "coffee shop"**
- **The algorithm searches on some web listing (e.g. Yelp) for a location in the general location in the selected category that is open at the selected time**
  - Verify via automated test that the correct remote API call is being made
- **If no locations are found, the algorithm returns that there were none found**
  - Verify via automated test that if given an impossible set of constraints (e.g. a coffee shop in Antarctica), algorithm reports failure

### Location Selection Notification
- **The app must send out an email at the close-out time of each meeting**
    - Verify close out email sent during the Weekly Manual Test
- **The email must contain the chosen location and the chosen time**
    - Verify that the time matches the schedule given as part of Regular Manual Testing
- **If not everyone could be accommodated, the email must include the people who this time didn't work for**
    - Verify via automated test that time selection algorithm returns correct list of excluded people
- **If no location could be found, the email will include that it searched for locations but couldn't find any that met the criteria. However, it will still list the best meeting time**
    - Verify via automated test that email renders without a location given

### Regular Manual Testing

Before every merge into `master`, and therefore every deploy, the person reviewing the pull request will run the branch locally and do the following test manually:
- Go to the home page
- Click on the create button
- Fill out the fields with sample data
    - Check that name field is limited to 50 characters
    - Check that all fields render
    - Check that duration is limited to multiples of 30
- Submit the meeting
    - Enter one test email to invite
- Go to the meeting page using invite link
    - Check that meeting name renders
    - Check that the invited email is listed
- Fill out one schedule with a fake name
- Run a command (only available in development) to make the decision immediately
- Check that the decision is during a free time, and that the decision email looks right

This won't test every aspect of the app, obviously, but it will address the UI aspects that are difficult to test automatically, as well as a core "golden path" of functionality.

### Weekly Manual Testing

Every week, we'll also conduct a more extensive manual test of the application's functionality to try catching edge cases and functionalities that are too costly to test every merge.

- Go to the home page
- Click on the create button
- One by one, try submitting the create form without the required fields
  - Verify that each attempt fails with the error being displayed correctly
- Submit a completed form, where the close-out time is very soon (in 5 minutes, say)
  - Enter one test email to invite
- Go to the meeting page using invite link
  - Test that invite link works on a mobile device, both iOS and Android
  - Fill out one schedule with a fake name
    - Check in the database that the name and email are associated with the schedule
- Once it's close-out time, check that a close-out email was received, with a time that matches the inputted schedule, and a location that matches the requested preferences
