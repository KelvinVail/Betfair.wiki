# Session
To interact with Betfair you will need to retrieve and pass a valid session token on every request.  Use the Session class to manage your active session and token. 

## Create a new session
Before you get started you will need a valid Betfair AppKey and account.
Pass your AppKey, Username and Password into the Session constructor.  If any of these values are null or empty you will receive an ArgumentNullException.

`var session = new Session("AppKey", "Username", "Password");`

Get a Session Token:

`var token = await session.GetSessionTokenAsync();`
