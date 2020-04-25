## User ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| name | varchar | name of the user
| email | varchar | email of the user
| permissionLevel | int | used to set authorizations (only editable by admin)

## Channel: ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| communityId | key | (optional) id of Community table; if NULL, then channel is for activity only

## Community: ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| name | varchar | name of the community group

## CommunityUser ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| userId | key | id of the User
| communityId | key | id of the Community
| receiveNotifications | boolean | whether user wishes to receive notifications of available events

## Activity: ##

| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| name | varchar | name of activity 
| communityId | key | (optional) id of Community
| channelId | key | id of channel id; all activities have their own channels for non-communal subscriptions
| description | varchar | user's description of the activity, applicable for multiple events (if re-occurring)
| location | varchar | address of the activity, or obvious location description
| event_frequency | enum | one-time or re-occurring

## Event: ##

| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| activityId | key | id of the Activity
| dateStart | date | date/time when event starts
| dateEnd | date | date/time when event ends
| notes | varchar | (optional) special notes particular to this event date (used only for re-occurring events).
| num_helpers_min | int | minimum helpers needed for the event
| num_helpers_ideal | int | requested number of helpers
| num_helpers_max | int | (optional) maximum number of helpers for event (i.e. the limit)
| location | varchar | (optional) defaults to the activity location; allows changing

## SignupResponse: ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| userId | key | id of the User
| eventId | key | id of the Event
| response | enum | response to the event: yes, no, maybe
| notes | varchar | (optional) any notes that user wishes to share for this event

## UserSubscriptions ##
| Field | Type | Description
| --- | --- | ---
| id | int | primary key
| userId | key | id of the User
| channelId | key | id of the Channel