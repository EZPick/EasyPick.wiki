# Problem Statement : 
One of the most difficult challenges any group project faces is the coordination of meeting times and locations around schedules. This issue is further magnified for brief project teams that want quick and easy solutions with a minimal investment in infrastructure. In addition, most of the tools currently available for group scheduling purposes don’t encompass the full scope of user needs, often only focusing on schedule organization or sharing but not deciding upon meeting locations. 

Existing services in this space range from deep enterprise solutions such as Microsoft Exchange to simple systems such as Doodle. The former have too much up-front setup for temporary teams while the latter are often barely helpful. For instance, to utilize Microsoft Exchange, users need to set up and fully integrate into the Microsoft ecosystem and suite of tools, which is an excessive up-front investment for short-term projects. On the other hand, systems such as Doodle and When2Meet offer barebones functionality and serve more as data aggregation services of user calendars rather than systems to help users make specific decisions. These low-setup alternatives either take too long to learn and use, or only provide a minimal amount of aid in gathering raw data for meeting coordination. For interim teams, the best decision-making solution should help users make better decisions, more easily, with minimal investment.

# Solution:

## Pages 

### Homepage
A simple homepage explaining what our service does, with a button to create a meetup. There will be no other functionality here as accessing an existing meetup will require a unique URL that will forward the user to another page. The simplicity of the page and the linear process of setting up a meeting will help keep the service easy to use and straightforward. 

![](https://github.com/EZPick/EasyPick/blob/master/home.PNG?raw=true)

### Create Page
This page will have a form for settingI've been checking up o the name for the meetup, a close-out time, and a general location (such as UW Campus or The Ave). After filling this out, the creator goes onto the Schedule Page.

### Schedule Page
On this page, the user fills in their weekly schedule by clicking open time slots in a calendar to mark their availability to travel to the given area. After filling this out, the user proceeds to the Location Quiz Page.

![](https://github.com/EZPick/EasyPick/blob/master/Schedule_Location.PNG)

### Location Quiz Page
Here, the user will fill out a short series of questions regarding meetup location preferences and attributes so that the service can make an informed decision. If the user is the original creator of the meetup, they are then sent to the Send Invites Page.

### Send Invites Page
On this page, the creator gets a confirmation page showing that their meetup has been created, and is given a unique URL to share via the built-in mail service or by manually sharing the link. They also have the option to send the URL via email to a list of up to 10 email addresses. Clicking on this invitation URL will send users to the Meetup Page.

### Meetup Page
On this page, the user can see a list of the names and emails of people who have already responded or been invited and have yet to respond. They can also enter their name and email to go to the Schedule Page from here. Users will be able to overwrite their previously set schedule by re-entering their already-used email address.

![](https://github.com/EZPick/EasyPick/blob/master/meetup.PNG)

### Decision Message
At closeout time, the system will send an email to all the participants in the meeting announcing the determined time and location of the meeting.

## Design Decisions
