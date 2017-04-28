# Models
## Meeting
Represents a meeting and maps from the language-specific representation of a meeting to the database layer.

Fields:
- Name (string)
- Closeout time (datetime)
- General location (street address string)
- Duration (int, in minutes)
- Decision (DB relation, can be null)

## Response
Represents a meeting response and maps from the language-specific representation of a meeting response to the database layer.

Fields:
- Name (string)
- Email (string)
- Schedule (Schedule as JSON)
- Location preferences (Location Preferences as JSON)

## Decision
Represents the decision the system came to for a time and place to meet.

Fields:
- Address (string)
- Name of location (string)
- Day of week (string)
- Time of day (string)

# Controllers
## MeetingController
Creates and retrieves meetings.
### /create
- Input:
    - meeting name (string)
    - closeout time (datetime)
    - general location (street address string)
    - duration (int, in minutes)
    - creator name (string)
    - email (string)
    - schedule (Schedule)
    - location preferencs (Location Preferences)
    - list of invite emails (email strings)
- Output:
    - success or fail response
    - sends Invite Emails, if applicable
    - queues job to call DecisionMaker#make decision at closeout time
    - responds with meeting ID, if success
### /get
- Input: 
    - meeting id (int)
- Output:
    - name (string)
    - closeout time (datetime)
    - general location (street address string)
    - respondents (list of name strings)
    - decision (Decision)


## ResponseController
Creates meeting responses out of information posted from the response view.
### /create
- Input:
    - name (string)
    - email (string)
    - location preferences (Location Preferences)
    - schedule (Schedule)
- Output: 
    - success or fail response

# Helpers
## DecisionMaker
DecisionMaker is a background worker run on a time schedule to check if it is a meeting's close out/decision time. If it is, it pulls all of the meeting responses from the database associated with the given meeting. Then it determines a location and time for meetings based on point values assigned to various attributes (with ties broken randomly), and notifies their members of the decisions. 
### make decision
- Input:
    - a Meeting (which is then used to get Responses)
    - Meeting Responses
- Output:
    - send Decision Emails through inline framework email functionality
    - save Decision

# Views
## Home
Gives the user an overview of the app and allows them to start the meeting creation process.
- Functionality: Presents a link to the Create page.

## Create
Presents the meeting creation form to be filled out by the meeting creator.
### open popup
- Output:
    - Opens Send Invites Popup
### submit
- Input:
    - Meeting Name (string)
    - Open Date (datetime)
    - Close Date (datetime)
    - General Location (street address string)
    - User First Name (string)
    - User Last Name (string)
    - User Email (email string)
    - Invite emails (list of email strings)
- Output : 
    - Posts data to MeetingController#create
- Includes Subview Components: Schedule, Location, Send Invites Popup

## Respond
Presents a response form for users to fill out and join the meeting with. Responses are posted to the ResponseController to be created into meeting response objects. 
### submit
- Input:
    - User First Name (string)
    - User Last Name (string)
    - User Email (email string)
- Output:
    - Posts data to ResponseController#create
- Includes Subview Components: Schedule, Location

## Meeting
Present a list of users who have responded so far and a link to the Respond page. Uses MeetingController#get to retrieve this information.

# Emails
## Decision Email
Show the time and location decided upon for the meeting, as well as a link to the Meeting page. This gets information from the DecisionHelper.

## Invite Email
Show information about the meeting and provide a link for the user to respond to the invite. This email receives information from the MeetingController#create which sends inline emails. 

# Subview Components
## Schedule
Schedule shows the days in a week and 30 minute time chunks that are selectable by the user. Selected time frames are posted in a list of custom datetime strings with the form post in the parent view. The form of the datetime string will be the weekday (M-F) and the start time of the 30 minute time chunk.

### value
- Output:
    - Returns a Schedule reflecting the current state of the input.

## Location
The Location subview shows a list of checkable location preferences that can be selected by the users and is posted with the form post in the parent view.

### value
- Output:
    - Returns Location Preferences reflecting the current state of the input.

## Send Invites pop up
The send invites pop up creates a section that allows the user to input a comma separated list of emails to be sent invites to respond to the meeting.

### value
- Output:
    - Email addresses entered.

# Data Definitions
## Schedule
A schedule is modeled as a list of Days. Each Day is a list of objects. These objects have an 'abstract' time (no date) and a boolean to represent availability.
## Location Preferences
Location preferences are modeled as an object with boolean values. The keys are:
- Wi-Fi
- Privacy (space)
- Quiet Noise Levels
- Access to Food & Drink
- Close to Bus Lines
- Parking Lot
- Open Late (past 10 PM)