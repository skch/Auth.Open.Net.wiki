# Use the common Login Screen

This diagram illustrates end-to-end login workflow for authentication using the Auth.Open.Net login screen:

![Authentication](../diagrams/uc-login.png)

The workflow consists of the following steps:

[1] user navigates to a protected page

It is the client responsibility to check the HTTP header for authentication token and user information. 

[2] open the common login screen

If it is not there, the page must redirect to the common login screen:

```
http://server.com/api/auth?response_type=code&
  client_id=CLIENT_ID&redirect_uri=REDIRECT_URI
```

User will see the login screen:
![Login](../images/login-screen.png)

After successful verification of users credentials the server redirects user back to the specified `REDIRECT_URI`

The application performs the following validations:

* The `CLIENT_ID` is registered with the system
* The `REDIRECT_URI` is associated with the client ID
* The email (login ID) provided by user exists in the database
* The hashed password matches the hash stored in the database
* The user record is not blocked/expired


