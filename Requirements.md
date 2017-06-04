# Requirements

## UI Requirements

### Homepage
- Tell the user what the website can do:
    - Tell the user the site is for planning meetings
    - Tell the user the site collects scheduling information
    - Tell the user they will receive a URL to send out
    - Tell the user a place & time will be selected automatically
- Provide a clear button to creating an event
 
### Create Event Page
- Users must be able to type a name for the event
- Users must be able to select a closing date & time when the meeting time & place will be decided
- Users can select a general location by searching on a map **NOTE: We decided to use drag and drop instead of address search because it's a better experience**
    - Users are told that a meeting will be found within a mile of their location **NOTE: We actually allow the user to choose the radius themselves**
- Users must be able to set the duration of the meeting
    - These intervals should be in 30 minute increments
- Entering a meeting name, closing date & time, a general location, and a meeting duration should be mandatory for confirming the event and proceeding forward in the process
- There should be a button to confirm creating an event
- Created event must be persisted with a unique ID
- Page must include Schedule and Location Attribute modules for the meeting being created
- After submission, the user must be presented with the Send Invites pop-up

### Schedule module
- Users should be informed of which meeting they are filling out a form for, through text at the top of the page with the meeting name **NOTE: This requirement is actually part of the Respond page**
- Users should also be informed of where the general location of the meeting is **NOTE: This requirement is actually part of the Respond page**
- Users must be able to view an abstract calendar week (no concrete dates, just weekday names) that has clearly selectable times
- Users must be able to toggle availability on times and days down to the half hour
- Users must be able to enter their name & email which will be associated with their schedule
- Entering a name and email is mandatory for proceeding forward

### Location Attribute module
- Users must be able to select zero or more attributes they desire from their meeting location from the following list: Wi-Fi, Privacy, Quiet Noise Levels, Access to Food & Drink

### Send Invites pop-up
- The user must be presented an optional field to enter up to 10 email addresses
    - These email addresses must be sent an automated email containing a link to the Meeting page for this meeting
- The user must be allowed to skip entering email addresses if they wish to share the invite link manually
- The website must present a working, unique event URL (containing the meeting's unique ID) for the Meeting page for this meeting

### Meeting Page
- Users must be able to see the list of names of people who have entered their schedules into this meeting invitation
- If the initial creator of the event input a list of emails to send automated invites, the list of email addresses who have not entered their schedules should also be displayed
- Once the meeting's closeout time has passed, this page must display the meetup time and location
- Users must be able to click a button to go to the Respond page
- In the event that someone leaves the group but has already submitted data, what should be done about their data?
    - The group can either overwrite their data by submitting a new meeting response given person's name and email, leave the data alone, or simply start a new meeting.

### Respond page

- User must be able to enter their name and email
- Name and email should be required to submit
- Page should include the Schedule and Location Attribute modules

## Functional Requirements

### User Identification
- Users will be uniquely identified by their email address
- If someone fills out a meeting form under an email that already exists for that meeting, the schedule and location preferences will overwrite the old data

### Time Selection Algorithm
- The time selection algorithm searches first for times with the specified duration that all respondents have free
    - If multiple of these are found, those with a higher "buffer" around them in people's schedules are prioritized
    - In the case of a "tie," a time is selected randomly
- If no times are found with 100% overlap, the algorithm searches for times with the highest overlap
    - The same prioritization and tie-breaking is used for these times as well

### Location Selection Algorithm
- The algorithm starts by tabulating the responses for each attribute, determining the most important preferences to the group by the highest percentage of respondents who checked that attribute
- The algorithm uses a hardcoded mapping to go from desired preferences to a category of location, e.g. "coffee shop"
- The algorithm searches on some web listing (e.g. Yelp) for a location in the general location in the right category that is open at the selected time
- If no locations are found, the algorithm returns that there were none found

### Location Selection Notification
- The app must send out an email at the close-out time of each meeting
- The email must contain the chosen location and the chosen time
- If not everyone could be accommodated, the email must include the people who this time didn't work for
- If no location could be found, the email will include that it searched for locations but couldn't find any that met the criteria. However, it will still list the best meeting time
