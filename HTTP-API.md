# General Information
Communicable Student Portal can communicate with other student portals through the HTTP API.

All API requests must have the `X-API-Key` header with the key being created in CommunicableStudentPortal.

All API requests start with your domain name (where CommunicableStudentPortal is hosted) followed by `/api`

# Endpoints
## Users
### Getting a User's Information
`GET /users/:userID`

Parameters:

`userID`: `String` (Required) - The User ID of the user to look up.

Body Parameters:

`safe`: `Boolean` (Required) - Whether to **NOT** include the user's sensitive information, including but not limited to: password (hashed), email address, session tokens.

### Adding or Changing a User's Stat
`PUT /users/:userID/statistics/:key`

Parameters:

`userID`: `String` (Required) - The User ID of the user to modify a stat of.

`key`: `String` (Required) - The stat to modify. If the stat doesnt exist, it will be created.

Body Parameters:

`value`: `String` (Required) - The new value of `key` of the user to modify.