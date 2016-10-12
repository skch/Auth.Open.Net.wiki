# Auth API: Authenticate

This diagram illustrates the internal API workflow of the custom authentication method:

![Authentication](../diagrams/api-auth.png)

This is the API call to authenticate user by login and password:

```
POST http://server.com/api/auth/password
{
  "client_id": "~api-client-id~",
  "client_secret": "~api-client-secret~",
  "login": "~user-name~",
  "password": "~secret-phrase~"
}
```
This is a response:

```
{
  "access_token": "~user-session-access-token~",
  "token_type": "bearer",
  "expires_in": 7500
}
```

