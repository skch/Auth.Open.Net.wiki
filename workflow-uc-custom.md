# Custom login authentication

This diagram illustrates the end-to-end workflow of user authentication using custom login screen:

![Authentication](diagrams/uc-custom.png)

The workflow consists of the following steps:

1. User navigates to a protected page. It is the client responsibility maintain user authentication status in session. 
2. If user was not authenticated, then redirect to the custom login page that.
3. The login page POST user entered credentials to the server. The client implementation may vare.
4. The server make an [API call](workflow-api-auth) to exchange user name and password to a temporary user token
5. The server makes the second [API call](workflow-api-user) to exchange the user token to the user ID.
6. It is the client responsibility to store the user token in the session to keep user loged-in. 

