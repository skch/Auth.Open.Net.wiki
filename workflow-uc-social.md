# Social networks authentication

This diagram illustrates the end-to-end workflow of user authentication using social networks (G+, Facebook, LinkedIn, etc.):

![Authentication](diagrams/uc-social.png)

The workflow initiated as an alternative pathe in the [custom login](workflow-uc-custom):

1. On the login screen user clicks on the social network login button and get redirected to the login screen of the selected provider. User must enters credentials and to confirm the requested access level.
2. The social network server redirects user back to the client application passing a confirmation *code*. The client app must follow the provider's instructions to exchange this code for the tokens and user info.
3. Finally the client application shall make an [Auth API call](workflow-api-social) to register the active user session and to receive the user token.

## Variations

If the user was not yet registered with your web site, then the API will create a temporary user record and generate a confirmation token. After user validates the email by clicking on the link the record will be activated. See the steps 3 to 5 of the [user registration](workflow-uc-register) use case. 
