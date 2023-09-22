The API can be accessed at `/api`.

## Users
Use the REST API to manage users collection.

### Create a User
Use the REST API to create new users.

Users must have a unique email address.

***

#### Request

##### Headers
`accept` recommend setting to application/json

##### Path Parameters
None

##### Request Body
Required

##### Request Body Format
JSON

##### Request JSON Attributes
| Name        | Description | Required?   |
|-------------|-------------|-------------|
| firstName   | string      |yes          |
| lastName    | string      |yes          |
| email       | string      |yes          |
| password    | string      |yes          |

##### Request Body Example


**`POST  /users`** 

```
{
  "name": "Odyssey1", 
  "type": "Yacht", 
  "length": 99
}
```

***

#### Response


##### Response Body Format
JSON

##### Response Statuses and Examples

**`Status: 201 Created`**

Successfully created user.

```
{
  "email":"thisemail@testemail.com"
}
```

**`Status: 403 Forbidden`**

Failed because email already exists. User emails must be unique.

```
{
  "success":"false",
  "error": "thisemail@testemail.com already exists"
}
```
 
**`Status: 500 Internal Server Error`**

Failed due to an error on the server. Check server logs.

```
{
  "success":"false",
  "error": "server error"
}
```
