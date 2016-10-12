# API Call: Get User Info

This diagram illustrates the internal API workflow of the get user ID method:

![Token to user](../diagrams/api-user.png)


```
POST http://server.com/api/auth/user
{
  "client_id": "~api-client-id~",
  "client_secret": "~api-client-secret~",
  "response_type": "code",
  "token": "~user-session-access-token~"
}
```
This is a response:

```
{
  "token_type": "user-id",
  "access_token": "~authenticated-user-id~",
  "expires_in": 7500
}
```

