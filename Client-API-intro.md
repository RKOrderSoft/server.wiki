## Intro
The API endpoint for OrderSoft is `${server ip}/api`. Each request should contain a client identification string (i.e. `'dotnet'`, `'js'`), and each authenticated request should contain a valid session ID.

The body of requests sent to the server should take the form:
```json
{
  "client": "${client name}",
  "sessionId": "${session id}",
  (any additional data)
}
```
(no session ID is required for requests to /api/test and /api/login)

All responses from the server will contain the following:
```json
{
  "ordersoft_version": "x.x.x",
  "status": "xxxxx"
}
```
Status contains one of `"OK"`, `"INVALID"`, `"SESSION_EXPIRED"` or `"UNAUTHORISED"`. In the event status is `"INVALID"`, an error message may be returned as `"reason"`.

## Authentication flow
Your application should begin by sending a POST request to `/api/test`. This will return the version of OrderSoft the server is running, and whether not your client is an "accepted client".

Before using any authenticated API functions, you should POST `/api/login` with a username and password in the body - this will return a session ID and access level. You may store this session ID in your client - by default, they expire 24 hours after being issued.

Now, any authenticated API functions can be accessed by sending your session ID in the request body.
If the server returns:
* `"status": "SESSION_EXPIRED"` - the session ID is expired - reauthenticate through `/api/login`
* `"status": "UNAUTHORISED"` - the logged in user does not have an appropriate accessLevel to perform the requested action