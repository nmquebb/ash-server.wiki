# Users & Authentication

Authentication is handled using [Pow by Dan Schultzer](https://github.com/danschultzer/pow). Auth is handled outside of the GraphQL endpoint and uses separate Auth and Session controllers.

Pow has a ton of plugins and additional functionality that can be added in so I recommend familiarizing yourself with it.

## Auth Header
By default Ash is looking for the token returned from signup or login requests to be used as an `authorization` header attached to requests.

## Endpoints

### `POST` `/auth/signup`
Default users are just email, username and passwords out of the box. Customize the migration and model to your liking.

```
Request Body:

{
  "user": {
    "email": "nick@ashserver.com",
    "username": "kidqueb",
    "password": "PowControlsPWReqs",
    "confirmPassword": "PowControlsPWReqs"
  }
}
```
```
Response:

{
  "data": {
    "renew_token": "...",
    "token": "..."
  }
}
```

### `POST` `/auth/login`
You can log a user in using either their `email` or `username`.

```
Request Body:

{
  "user": {
    "email": "nick@ashserver.com",
    "password": "PowControlsPWReqs",
  }
}

- or -

{
  "user": {
    "username": "kidqueb",
    "password": "PowControlsPWReqs",
  }
}
```

```
Response:

{
  "data": {
    "renew_token": "...",
    "token": "...",
    "user": {
        "email: "nick@ashserver.com"
        "username: "kidqueb"
    }
  }
}
```

### `POST` `/auth/renew`
You'll want to look into Pow and it's configuration on how to handle renewing tokens and persistent sessions if that's something you'll need.

### `GET` `/auth/me`
Returns the authorized user. Typically check this then determine if the token needs to be renewed.

```
{
  "data": {
    "user": {
        "email: "nick@ashserver.com"
        "username: "kidqueb"
    }
  }
}
```