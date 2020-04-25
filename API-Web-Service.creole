===Root URI: 
{{{ https://{hostname}/api/v1 }}}
----
===Access:\\
The web service will only be accessible from an application with an appropriate API key.  It will not be a public API.  The application will require a logged in user (which it authenticates itself) then accesses data in the context of that user by including the user id with the resource URI.

----
===Resource URIs:
| **URI** | **HTTP Method** | **Description** |
| /users | GET | obtain list of users |
| /users/{userid} | GET | get user with database ID of {id} |
| /users | POST | create new activity |
| /users/{userid} | PUT | update user with database ID of {id} |
| /users/{userid} | DELETE | delete user with database ID of {id} |

| **URI** | **HTTP Method** | **Description** |
| /users/{userid}/activities | GET | obtain list of activities for user {userid} |
| /users/{userid}/activities/{id} | GET | get activity with database ID of {id} |
| /users/{userid}/activities | POST | create new activity |
| /users/{userid}/activities/{id} | PUT | update activity with database ID of {id} |
| /users/{userid}/activities/{id} | DELETE | delete activity with database ID of {id} |