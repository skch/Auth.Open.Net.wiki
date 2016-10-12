# The user activation workflow

This diagram illustrates the internal API workflow of the user email validation method:

![Token to user](../diagrams/api-activate.png)

The API call to register user:

```
http://server.com/api/auth/validate?token=VALIDATION_TOKEN
```

The response is an HTML message that will be displayed to the user in the browser. In all cases the response code is 200.

