* Create and retrieve information about stores.
* Create, retrieve, search for, update, and delete items in those stores.
* Create tags, link them to items, and search for them with specific tags.
* Add user authentication to the client apps using the API. 


### Example Value:
``{``
  ``"name": "string",``
  ``"tags": [``
    ``{``
      ``"name": "string",``
      ``"id": 0``
    ``}``
  ``],``
  ``"items": [``
    ``{``
      ``"name": "string", ``
      ``"price": 0,``
      ``"id": 0``
    ``}``
  ``],``
  ``"id": 0``
``}``
### Store Schema

**Properties** | **Type** | **Required** |****Description****
-- | -- | -- | --
**store** |   | Required | Created store
name | string | Required |  
**tags** |   | Required | Tags in the store
name | string | Required |  
id | integer | Required |  
****items**** |   | Required | Items stocked in the store
name | string | Required |  
price | number | Required |  
id | integer | Required |  
****id**** | integer | Required | Store ID


Kurro Stores REST API Headers


The headers for the Kurro Stores REST API will depend on the type of request being made. Generally, the headers will include the following:

• Content-Type: The type of content being sent in the request.

• Authorization: The authentication credentials for the user making the request
* Accept: The type of response expected from the server.

• X-Requested-With: The type of request being made (e.g. XMLHttpRequest).

• Cache-Control: The caching policy for the request.

• User-Agent: The type of user agent
