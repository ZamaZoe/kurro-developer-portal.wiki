# Getting Started 
Stores
GET /store/{store_id}
Query parameters

Name | Description
-- | --
store_id *integer(path) |  

Response
Code | Description | Links
-- | -- | --
200 | OK
```json
{
  "items": [
    {
      "price": 0,
      "name": "string",
      "id": 0
    }
  ],
  "tags": [
    {
      "name": "string",
      "id": 0
    }
  ],
  "name": "string",
  "id": 0
}
```
DELETE /store/{store_id}
Path parameters

Name | Description
-- | --
store_id *integer(path) |  

Response 
default errors
```json
{
  "errors": {},
  "message": "string",
  "code": 0,
  "status": "string"
}
```

POST /store
Parameters
Try it out
No parameters

Request body*
```json
{
  "name": "string"
}
```
Response


Code | Description | Links
-- | -- | --
201 | Created

{
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "items": [
    {
      "price": 0,
      "id": 0,
      "name": "string"
    }
  ],
  "id": 0,
  "name": "string"
}

# Items
GET /item/{item_id}

Path Parameters

Name | Description
-- | --
item_id *integer(path)


Code | Description | Links
-- | -- | --
200 | OK

```json
{
  "price": 0,
  "name": "string",
  "id": 0,
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "store": {
    "id": 0,
    "name": "string"
  }
}
```

PUT /item/{item_id}

path parameters

Name | Description
-- | --
item_id *integer(path) |  


```json
{
  "price": 0,
  "store_id": 0,
  "name": "string"
}
```
Response



Code | Description | Links
-- | -- | --
200 | OK

```json
{
  "price": 0,
  "name": "string",
  "id": 0,
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "store": {
    "id": 0,
    "name": "string"
  }
}

```


422 | Unprocessable Entity
-- | --

DELETE /item/{item_id}

path parameters

Name | Description
-- | --
item_id *integer(path) |  

Response


Code | Description | Links
-- | -- | --
default | Default error response

```json
{
  "errors": {},
  "status": "string",
  "message": "string",
  "code": 0
}
```
GET /item
Response
Code | Description | Links
-- | -- | --
200 | OK

```json
[
  {
    "price": 0,
    "name": "string",
    "id": 0,
    "tags": [
      {
        "id": 0,
        "name": "string"
      }
    ],
    "store": {
      "id": 0,
      "name": "string"
    }
  }
]
```


POST /item
Parameters
Try it out
No parameters

Request body*
```json
{
  "price": 0,
  "name": "string",
  "store_id": 0
}
```
Response 

Code | Description | Links
-- | -- | --
201 | Created

Media type

application/json
Controls Accept header.


```json
{
  "price": 0,
  "name": "string",
  "id": 0,
  "tags": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "store": {
    "id": 0,
    "name": "string"
  }
}
```

# Tags
## Query

GET/store/{store_id}/tag

Name | Description
-- | --
store_id *integer(path) |  


### Response
```json
[
  {
    "items": [
      {
        "name": "string",
        "id": 0,
        "price": 0
      }
    ],
    "store": {
      "name": "string",
      "id": 0
    },
    "name": "string",
    "id": 0
  }
]
```

POST /store/{store_id}/tag


Name | Description
-- | --
store_id *integer(path) |  

Request body Required

Sample Request
````json
{
  "name": "string",
  "store_id": 0
}
````

Sample Response 
```json
{
  "items": [
    {
      "name": "string",
      "id": 0,
      "price": 0
    }
  ],
  "store": {
    "name": "string",
    "id": 0
  },
  "name": "string",
  "id": 0
}
```

POST /item/{item_id}/tag/{tag_id}
Parameters

Name | Description
-- | --
tag_id *integer(path) |  
item_id *integer(path) |  

Sample Response


Code | Description | Links
-- | -- | --
201 | Created



````json
{
  "items": [
    {
      "name": "string",
      "id": 0,
      "price": 0
    }
  ],
  "store": {
    "name": "string",
    "id": 0
  },
  "name": "string",
  "id": 0
}

````

DELETE /item/{item_id}/tag/{tag_id}


Name | Description
-- | --
tag_id *integer(path) |  
item_id *integer(path) |  

Response
```json
{
  "message": "string",
  "tag": {
    "items": [
      {
        "name": "string",
        "id": 0,
        "price": 0
      }
    ],
    "store": {
      "name": "string",
      "id": 0
    },
    "name": "string",
    "id": 0
  },
  "item": {
    "store": {
      "name": "string",
      "id": 0
    },
    "name": "string",
    "id": 0,
    "price": 0,
    "tags": [
      {
        "name": "string",
        "id": 0
      }
    ]
  }
}

```

GET /tag/{tag_id}

Parameters

Name | Description
-- | --
tag_id *integer(path) |  

Response


Code | Description | Links
-- | -- | --
200 | OK


```json
{
  "items": [
    {
      "name": "string",
      "id": 0,
      "price": 0
    }
  ],
  "store": {
    "name": "string",
    "id": 0
  },
  "name": "string",
  "id": 0
}
```
DELETE /tag/{tag_id}
Parameters

Name | Description
-- | --
tag_id *integer(path) |  

Response

Code | Description | Links
-- | -- | --
202 | Deletes a tag if no item is tagged with it.



```json
{
  "message": "Tag deleted."
}
```


400 | Returned if the tag is assigned to one or more items. In this case, the tag is not deleted. | No links
-- | -- | --
404 | Tag not found.


# USERS
POST /register
Parameters

No parameters

Request body*

```json
{
  "username": "string",
  "password": "string",
  "email": "string"
}
```
Response

Code | Description | Links
-- | -- | --
422 | Unprocessable Entity

Default Error Reponse
```json
{
  "status": "string",
  "code": 0,
  "message": "string",
  "errors": {}
}
```

POST /login
Parameters
Try it out
No parameters

Request body*
```json
{
  "username": "string",
  "password": "string"
}
```
Response
access token

POST /refresh

Parameters
Try it out
No parameters

Responses

POST /logout

Code | Description
-- | --

GET /user/{user_id}


Name | Description
-- | --
user_id *integer(path) |  

Response

Code | Description | Links
-- | -- | --
200 | OK

```json
{
  "username": "string",
  "password": "string",
  "id": 0
}
```

GET /user/{user_id}

parameters

Name | Description
-- | --
user_id *integer(path) |

Response

Code | Description | Links
-- | -- | --
200 | OK

```json
{
  "password": "string",
  "username": "string",
  "id": 0
}
```
DELETE /user/{user_id}
parameters

Name | Description
-- | --
user_id *integer(path) |  

Response
default errors
````json
{
  "errors": {},
  "message": "string",
  "code": 0,
  "status": "string"
}
````



# Pagination
```json
{
total | integer
-- | --
total_pages | integer
first_page | integer
last_page | integer
page | integer
previous_page | integer
next_page | integer
}
```

```json


total | integer
-- | --
total_pages | integer
first_page | integer
last_page | integer
page | integer
previous_page | integer
next_page | integer

```



total | integer
-- | --
total_pages | integer
first_page | integer
last_page | integer
page | integer
previous_page | integer
next_page | integer


