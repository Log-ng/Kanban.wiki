> **SeatMap Authentication**
>
> How client connection to server

# Summary
- This spec is used for API specification

## Token expired
### Token expired Error:
- Status code 403
````json
{
    "status": 403,
    "token": "Token invalid or expired",
}
````

## Login
### POST: `/server/index.php`
controller: login

- The API is used when a user want to sent a login request.

- Params:

|Params	|Type	|Require|
|--------------|-------|------|
|username|	string|	true|
|password	|string|	true|
|controller | string | true

- Response:

  - Success
````json
{
    "message": "Login successful",
    "status": "Success",
    "fullname": "fullnameUser",
    "accessToken": "accessToken",
    "refreshToken": "refreshToken"
}
````
  - Failure
````json
{
    "status": "Fail",
    "message": "Login failed!",
}
````

> AccessToken and RefreshToken is interpreted as a key to perform different request (authentication that it is a request sent by a logged in user)
>
>

### GET: `/server/index.php`
controller: getUser

- Request:

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````
- Response:

  - Success
````json
{
    "status": "Success",
    "users": "userList",
    "totalUser": "total all users",
}
````

### Sign up: `/server/index.php`
controller: signUp

- Request:
  - Params:

|Params	|Type	|Require|
|--------------|-------|------|
|fullname|	string|	true|
|username|string|	true|
|password|string|	true|

- Response:

  - Success
````json
{
   "status": "Success",
   "message": "Sign up completed!",
}
````
  - Failure
````json
{
    "status": "Sign up failed.",
    "message": "Error message",
    "field" : "Error field"
}
````

### KanBan: `/server/index.php`

#### Column:

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````
 - GET: controller: columns
 - POST: controller: addNewColumn
````json
{
    "controller": "addNewColumn",
    "boardId": "board-2",
    "columnId": "columnId",
    "order": "Numboer of order",
    "title": "title"
}
````
 - DELETE: controller: deleteColumn
 - PUT: controller: dropColumn
 - PUT: controller: titleColumn
#### Card:

  - Headers: 
````json
{
    "Authorization": "accessToken"
}
````
 - GET: controller: cards
 - POST: controller: addNewCard
````json
{
    "controller": "addNewCard",
    "cardId": "cardId",
    "columnId": "columnId",
    "boardId": "boardId",
    "title": "title",
    "description": "description",
    "priority": "priority",
    "order": "Number of order"
}
````
 - DELETE: controller: deleteCard
 - PUT: controller: updateCard
 - PUT: controller: titleColumn
 - GET: controller: card
 - PUT: controller: dropCardOneColumn
 ````json
{
    "controller": "dropCardOneColumn",
    "addedIndex": "Number of addedIndex",
    "removedIndex": "Number of removedIndex",
    "cardId": "cardId",
    "columnId": "columnId"
}
````
  - PUT: controller: dropCardMulCol
 ````json
{
    "controller": "dropCardMulCol",
    "oldColumnId": "oldColumnId",
    "newColumnId": "newColumnId",
    "oldIndex": "Number of oldIndex",
    "newIndex": "Number of newIndex",
    "cardId": "cardId",
    "lastIndexInNewCol": "the last element in newCol"
}
````
 - Delete: controller: addUserInCard
 - POST: controller: deleteUserInCard


## Diagram database:
<img width="449" alt="diagram" src="https://user-images.githubusercontent.com/86917900/195483093-ee9faa15-a560-424c-ab43-e0bf8fbc8755.png">
