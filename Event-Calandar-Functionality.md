## Description

The Bot's event functionality allows users to save upcoming group events using the !newevent command. These events will be announced by the bot when their date and time occurs.

## Details

Initially, when a user creates an event using the !newevent command, the bot stores the information for the event in its database as well as in a running list of "active" events. An embed is returned confirming the requested event information.

Within the bot, a timer ticks once per minute. Every time this timer ticks, it checks to see if any of the active events have occurred. When it determines that an event has occurred, the bot generates an embed based on the event information and displays an embed announcing the event in whichever channel !setEventTarget was used in.

![Event Announcement Example](https://i.imgur.com/bsIFZFj.png)

Additionally, users can use the !showevent command to view any event stored within the bot (so long as the event is active). 
Furthermore, users can use !rsvp to add their name to the event, indicating their interest in attending. 
Users can also use !editevent to change various parameters of the event. Such as the events date, mentions options, and more. The only field that cannot be modified is the event name as the bot uses the event name as the "index". In other words, no two active events may have the same name and once made an event's name may not be changed. This was implemented to allow users to retrieve events based on their name rather than a difficult to remember numeric ID.