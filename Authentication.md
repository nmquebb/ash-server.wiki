# Users & Authentication

Authentication is handled using [Pow by Dan Schultzer](https://github.com/danschultzer/pow). Auth is handled outside of the GraphQL endpoint and uses separate Auth and Session controllers.

Pow has a ton of plugins and additional functionality that can be added in so I recommend familiarizing yourself with it.

## Endpoints

### `POST` `/auth/signup`
Default users are just email, username and passwords out of the box. Customize the migration and model to your liking.

```
Request Body:

{
  "user": {
    "email": String,
    "username": String,
    "password": String,
    "confirmPassword": String"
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

```
Request Body:
{
  "user": {
    "email": String,
    "username": String,
    "password": String,
    "confirmPassword": String"
  }
}
```

### `POST` `/auth/renew`