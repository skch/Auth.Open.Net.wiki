# Reset Password

This diagram illustrates the end-to-end workflow of resetting password using custom login screen:

![Authentication](../diagrams/uc-reset.png)

The workflow:

[1] User navigates to the reset password URL

```
http://server.com/api/user/reset?client_id=CLIENT_ID
```

[2] User enters his/her email address and sends it to the server

[3] The API server generates temporary password reset token and sends the confirmation URL by email to the address specified by user

[4] If user has access to this email and clicks the URL he will be redirected to the following URL:

```
http://server.com/api/user/change?token=PASSWORD_TOKEN
```

[5] As soon as user clicks on this link the API deactivates user record and displays a form to enter new password. User fills the form and sends the new password to the server.

[6] The Auth server updates and activates the user record and displays the confirmation message to the user. The Auth server can be configured to send second email message confirming the password has been changed.