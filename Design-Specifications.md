# Problem Statement: 
One of the most difficult challenges any group project faces is the coordination of meeting times and locations around schedules. This issue is further magnified for brief project teams that want quick and easy solutions with a minimal investment in infrastructure. In addition, most of the tools currently available for group scheduling purposes don’t encompass the full scope of user needs, often only focusing on schedule organization or sharing but not deciding upon meeting locations. 

Existing services in this space range from deep enterprise solutions such as Microsoft Exchange to simple systems such as Doodle. The former have too much up-front setup for temporary teams while the latter are often barely helpful. For instance, to utilize Microsoft Exchange, users need to set up and fully integrate into the Microsoft ecosystem and suite of tools, which is an excessive up-front investment for short-term projects. On the other hand, systems such as Doodle and When2Meet offer barebones functionality and serve more as data aggregation services of user calendars rather than systems to help users make specific decisions. These low-setup alternatives either take too long to learn and use, or only provide a minimal amount of aid in gathering raw data for meeting coordination. For interim teams, the best decision-making solution should help users make better decisions, more easily, with minimal investment.

# Solution:

## Pages 

### Homepage
A simple homepage explaining what our service does, with a button to create a meetup. There will be no other functionality here as accessing an existing meetup will require a unique URL that will forward the user to another page. The simplicity of the page and the linear process of setting up a meeting will help keep the service easy to use and straightforward. 

![](https://github.com/EZPick/EasyPick/blob/master/Home.PNG?raw=true)
(Home Page)


### Create Page
This page will have a form for setting up the name for the meetup, a close-out time, and a general location (such as UW Campus or The Ave). In this form radio buttons are used to ensure only one location is picked. A grid system is used to allow users to select cells in order to identify which days and times they would be available. The grid system is used because it makes it easier to see and select the available days and times. Checkboxes are used for selecting location features so that the user can pick multiple features if desired. The schedule page sections for filling in the schedule and location quiz are included. After filling this out, the creator goes onto the Schedule Page.

![](https://github.com/EZPick/EasyPick/blob/master/Schedule.PNG?raw=true)
(Create Meeting Page)


### Schedule Page
On this page, the user fills in their weekly schedule by clicking open time slots in a calendar to mark their availability to travel to the given area. After filling this out, the user proceeds to the Location Quiz.

#### Schedule & Location Form
Here, the user will fill out a short series of questions regarding available times, meetup location preferences, and other attributes so that the service can make an informed decision. If the user is the original creator of the meetup, they are then sent to the Send Invites Page.

![](https://github.com/EZPick/EasyPick/blob/master/Meetup.PNG?raw=true)
(Time & Location Form Page)


### Send Invites Page
On this page, the creator gets a confirmation page showing that their meetup has been created, and is given a unique URL to share via the built-in mail service or by manually sharing the link. They also have the option to send the URL via email to a list of up to 10 email addresses. Clicking on this invitation URL will send users to the Meetup Page.

### Meetup Page
On this page, the user can see a list of the names and emails of people who have already responded or been invited and have yet to respond. They can also enter their name and email to go to the Schedule Page from here. Users will be able to overwrite their previously set schedule by re-entering their already-used email address.

### Decision Message
At closeout time, the system will send an email to all the participants in the meeting announcing the determined time and location of the meeting. Since the initial option to send out emails to participants through the application was capped at 10 emails, this cap will also hold for decision emails. We reason that for reasonable uses of this application, scheduling more than 10 people would require more complex coordination that this application is intended to provide. Although these use cases with larger numbers of participants could be seen while using this application, we reason that this cap is reasonable for the expected use cases.

## Design Decisions

### Day-of-week vs. Concrete Dates
Sometimes, a group wants to set up a one-time meeting on a specific date (or date range), while other times they want to find a place in their weekly schedule to have recurring meetings. When2Meet allows a creator to choose between these two options.

Although it might add some value to have both, we have decided for the scope of this project to focus on weekly/recurring meetings. We think it is more likely that a location would be predetermined for one-time meetings, and the bigger payoff of scheduling a recurring meeting would make people more likely to use a service like this instead of scheduling it manually.

### User Accounts
Because our tool is intended for people making ad-hoc teams and should have a low initial investment, no account is required to create or respond to an invite. Respondents will be asked to provide an email to uniquely identify them to any who desire to view the event. A list of emails displayed will identify the people who have responded. If the creator of the event chose to send invitations through the application (which has a max of 10 automatic invites), the app can display the emails of those who have not yet responded as well.

This identification by email will allow for better usability when determining who is available. We compared this to another simple ID system using names but we determined that collisions could arise from this. This also allows a participant to redo their schedule input if they so desire, as providing the same email that they used in the initial scheduling would result in the previous data being overwritten.

### Closeout Timing

There will be a time dictated to be when a created event will stop taking data and will output the determined time and location of the meeting. This will mean that all inputs are accounted for at the time of closeout and everyone who is involved will be able to view the final results at a pre-set time. Anyone who has not filled out the survey by the closeout time will not be included in the decision.

In the event that a person who was invited did not submit information but was part of a mailing list input to the application, the decision email will still be sent to them as they are still a part of the decision. From this point, if they are no longer participating but remained a part of the list, they can ignore the email.

## Determining Times and Locations
### Simple Decision Case
Times where there is a clear best time and location would be clearer due to the arrangement of the submitted time schedules. Such a situation would make it easy to pick which time and location is best.

### Case of Many Working Times
The main goal of Easy Pick is to reduce complexity and overthinking, so if there are many times which work equally well, the tool should still choose just one of them. It should take into account, however, things like buffer time (people most likely prefer meetings they don’t have to rush to).

### Case of Less than 100% Overlap
Sometimes there will be no possible meeting time that works for everyone. In this case, the algorithm should select one of the best times (which the most people can make) and should make clear that there are some people who the time doesn’t work for. This display should clearly specify who is accounted for and who is not in addition to the general meeting time and destination.

### Mapping Preferences to Locations
Although this is a place for potential improvement if this product were to gain wide use, in our MVP there will be some fairly simple mapping from preferences to categories of locations that’s manually created.

