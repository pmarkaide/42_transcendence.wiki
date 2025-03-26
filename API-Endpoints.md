## User

### `/user/register`
* Registers a new user
#### Type: POST
#### Request body:
```
{
  "username": "foo",
  "email": "foo@bar.com",
  "password": "password123"
}
```
#### Responses
```
200: Successful operation
{
  "id": 1,
  "username": "foo"
}
```

```
400: User error
{
  "error": "Username already in use"
}
```

```
500: Server error
{
  "error": "internal server error"
}
```

### `/user/login`
* Logs in a user
#### Type: POST
#### Request body:
```
{
  "email": "foo@bar.com",
  "password": "password123"
}
```
### Responses:
```
200: Successful operation
{
  "auth_token": "the auth token"
}
```

```
400: User error
{
  "error": "Invalid password"
}
```

```
500: Server error
{
  "error": "internal server error"
}
```

### `/user/logout`
* Logs out a user
#### Type: POST
#### Request body:
```
{
  "auth_token": "token of user to log out"
}
```
### Responses:
```
200: Successful operation
{
}
```

```
400: User error
{
  "error": "Invalid token"
}
```

```
500: Server error
{
  "error": "internal server error"
}
```
## Game

### `/game/new`

