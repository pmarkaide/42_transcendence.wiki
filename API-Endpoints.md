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
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```

***

### `/user/{userId}`
* Get user information
#### Type: GET
#### Responses:

* **TODO**


***

### `/user/{userId}`
* Updates user information
#### Type: PUT
#### Request body:

* **TODO**

***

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
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```

***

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
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```
## Game

### `/game/new`
* Creates a new game
#### Type: POST
#### Request body:
```
{
  "id_player1": 1,
  "id_player2": 2 
}
```

#### Responses
```
200: Successful operation
{
  "game_id": 1
}
```

```
400: User error
{
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```

***

### `/game/{gameId}`
* Returns game information by id
#### Type: GET
#### Responses:

```
200: Successful operation
{
  "game_id": 1,
  "id_player_1": 1,
  "id_player_2", 2,
  "status": "not_started", // not_started/running/finished/aborted
  "scores": { ... }, // Current score or final score if game finished
}
```

```
400: User error
{
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```

## Matchmaking

### `/matchmaking/add`
* Add user to the matchmaking queue
#### Type: POST
#### Request body:

```
{
  "id_player": 1
}
```

#### Responses

```
200: Successful operation
{
  "id_player": 1
}
```

```
400: User error
{
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```

***

### `/matchmaking/remove`
* Remove user from the matchmaking queue
#### Type: POST
#### Request body:

```
{
  "id_player": 1
}
```

#### Responses

```
200: Successful operation
{
  "id_player": 1
}
```

```
400: User error
{
  "error": "string"
}
```

```
500: Server error
{
  "error": "string"
}
```