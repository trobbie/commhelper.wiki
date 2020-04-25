# Community Helper #

Community helper is intended to help communities organize helpers for events.

* [Entities (Details)](https://github.com/trobbie/commhelper/wiki/Entities)
* [API Web Service](https://github.com/trobbie/commhelper/wiki/API-Web-Service)
* [Environments and Development workflow](https://github.com/trobbie/commhelper/wiki/Deployment)

## Background ##

This project humbly originated from an intention of helping my wife organize babysitting for us with all the wonderful volunteers we have at our church. The end goal is to aid organizing for any event for any type of community.

## Entities (Summary): ##

The following entities exist:
(Details [HERE](https://github.com/trobbie/commhelper/wiki/Entities))

* Community - A group of people.  By being a part of a community, you effectively subscribe to a channel that informs you of activities connected to that community.
* Channel - Represents a subscribable entity, which notifies subscribed users of events connected to that channel.  Channels are effectively either communities (which notifies for multiple activities) or single activities. 
* User - Anyone able to login.
* Organizer - A user organizing an activity.
* Activity - Something needing help.  Could be single occurrence, open to future occurrences, or reoccurring at specific intervals.  This need not be connected to a community.
* Event - An activity occurring at a specific date/time.

A user could subscribe to a community/channel, or to specific activities without being in the community.


## Questions to be answered ##

* When user logs in, how will they see a list of communities or activities to which they can subscribe?  The concern is for privacy.  This may mean, communities may need organizers (activities already have), and organizers invite people to their community.  Or all users could be allowed to see "public" headers of communities/activities and request subscription.  More possibilities exist.


## Case Scenarios: ##

1. A user logs in and sees an event list, representing events that are coming up where they could help.  They choose one to view details.  They select whether they will commit, are unavailable, or it is still a possibility.  The app thanks them for giving a response and goes back to the event list.

2. A user subscribes to a community.  From then on, their event list includes all events from activities registered to that community.

3. A user subscribes to a specific activity, implying they are not interested in other events for the activity's community.

4. An organizer logs in and navigates to their created activities.  They add a new activity under a community.  Any users belonging to the community will have their event list updated.

5. An organizer logs in and navigates to their created activities.  They edit details.  Any committed helpers of the activity gets notified (e.g. email) of the changes.



## UI Components: ##

* MAIN: The main screen, after login, shows all events coming up for all the user's subscribed communities. Next to the list would be a readonly calendar of months, first being current month, to aid visualization of when events are occurring. It will have a sidebar for further administration.

* ACTIVITY: Gives general details regarding an activity; these details would remain same even on a reoccurring event (e.g. name, location, connected community/channel).

* EVENT: Gives details inherited from parent activity as well as those specific to this particular event (e.g. dates, times, needed number of helpers).  This component will be a sub-component of the parent activity.

* SIDEBAR: Used to navigate between event list, user's created activities, user's channels.

* COMMUNITY: (edit - admin only for now)




## PROJECT PLAN: SUBTASKS ##

1. [X] Create prototype visual layout
1. [X] Create activity list and details
    1. [X] This includes viewing and editing simple activity entity, and list interaction
    1. [X] For dev environment, create a quick data access layer that the data service layer
    1. [ ] For test environment, make permanent container and add database layer
    1. [ ] Once simple activity in place, expand to include all activity fields
1. [ ] Expand activity entity into the full-blown "event" entity
    1. [ ] Add simple event connection to activity
    1. [ ] Expand simple event to full entity fields
1. [ ] Add "Help Needed" front page listing events
    1. [ ] Create list, filtered for user
    1. [ ] Add calendars UI
1. [ ] Create community groups

Any order:
* Add authentication
* Add permanent database access layer (or web service implementation)