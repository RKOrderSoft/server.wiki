API endpoint is `${server ip}/api/`
All responses contain:
* `ordersoft_version`: ordersoft server version
### `test`
#### POST
* Params
  * `test`: true
* Response codes & params:
  * 200: accepted client
  * 400: not an accepted client, or malformed request
    * `reason`: reason for 400 code

### `login`
#### POST
* Params
  * `username`: username to log in with
  * `password`: password to log in with
* Response codes & params:
  * 200: login success
    * `sessionId`: new session ID to be sent back with each authenticated request (expires after 24 hours by default)
    * `accessLevel`: the access level of the user authenticated
  * 401: login failure (unauthenticated)
    * `reason`: reason for login failure (incorrect, etc.)
  * 400: malformed request or unaccepted client
    * `reason`: missing field or client error

### `order`
#### GET
