# General Information
Communicable Student Portal can communicate with other student portals through the HTTP API.

All API requests must have the `X-API-Key` header with the key being created in CommunicableStudentPortal.

All API requests start with your domain name (where CommunicableStudentPortal is hosted) followed by `/api`

# Endpoints
## Users
### Getting a User's Information
`GET /users/:id`

Parameters:

`safe`: `Boolean` (Required) - Whether to **NOT** include the user's sensitive information, including but not limited to: password (hashed), email address, session tokens.

