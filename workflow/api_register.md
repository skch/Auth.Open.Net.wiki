# API call to register user

This diagram illustrates the internal API workflow of the registration method:

![Authentication](../diagrams/api-register.png)

The API call to register user:

```
POST http://server.com/api/auth/register
{
  "client_id": "~api-client-id~",
  "client_secret": "~api-client-secret~",
  "email": "~user-email~",
  "password": "~secret-phrase~",
  "user_info": {
    ... additional user information ...
  }
}
```
This is a response:

```
{
  "access_token": "~user-email-validation-token~",
  "token_type": "validation",
  "expires_in": 7500
}
```

Note that the applicatio shall not display the token to user, because the user suppose to receive it in the email.
