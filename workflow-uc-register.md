# User Registration

This diagram illustrates the end-to-end workflow of user registration using custom login screen:

![Authentication](diagrams/uc-register.png)

The workflow:

1. User enters registration information and login page posts it to the registration page. 
2. The registration page makes an [API call](workflow-api-register) to register new user.
3. If there are no error, the API creates an inactive recored for the new user and generates temporary activation token. The API server sends the activation link to the user by email.
4. User clicks on the activation link that leads directly to the [API URL](workflow-api-activate).
5. If there are no errors, then the API server activates the user record and displays the confirmation message to the user.


