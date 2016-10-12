# API Call: Authenticate using a Social Network ID

This diagram illustrates the internal API workflow of the authentication method for users already authenticated through a social network:

![Authentication](../diagrams/api-social.png)

[1] the API call to authenticate user by password:

```
POST http://server.com/api/auth/social
{
  "client_id": "~api-client-id~",
  "client_secret": "~api-client-secret~",
  "login": "~user-name~",
  "domain": "~social-domain~",
  "token": "~social-token~"
}
```
This is a response you would receive if user is already registered:

```
{
  "access_token": "~user-session-access-token~",
  "token_type": "bearer",
  "expires_in": 7500
}
```

This is a response you would receive if the user logs in for the first time:

```
{
  "access_token": "~user-access-confirmation-token~",
  "token_type": "confirmation",
  "expires_in": 300
}
```

