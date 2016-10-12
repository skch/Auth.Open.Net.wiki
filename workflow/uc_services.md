# The multi-tier authentication workflow

This diagram illustrates the end-to-end workflow of user authentication in a four-tier architecture:

![Authentication](../diagrams/uc-services.png)

The workflow consists of the following steps:

1. The web server make an [API call](api_auth.md) to receive a temporary user token 
2. The server makes the second [API call](api_user.md) to exchange the user token to the user ID.
3. The web app make a call to the service app and passes the user authentication token.
4. The service app makes the same [API call](api_user.md) to exchange the user token to the user ID. The service app may use this information to authorize user to access this resources.


