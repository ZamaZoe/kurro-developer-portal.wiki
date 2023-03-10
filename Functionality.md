# Introduction
Kurro API enables developers to quickly and efficiently build powerful **store-related applications** using well-defined **resources** and **parameters**, providing an easy-to-use interface for performing all significant CRUD operations. It uses a simplified version of the Representational State Transfer ([REST](https://en.wikipedia.org/wiki/Representational_state_transfer)) architecture to allow for easy integration with other applications and services. Accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes.



 API enables developers to quickly and efficiently build powerful store-related applications using well-defined resources and parameters, providing an easy-to-use interface for performing all significant CRUD operations, reading, updating, and deleting store resources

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





 Kurro Stores REST API
Objects and Fields  Objects: 
 1. Customers: This object contains information about customers, such as name, address, email, phone number, and payment information.  
2. Products: This object contains information about products, such as name, description, price, and availability. 

 Kurro Stores REST API  Fields   1. Products: This field contains information about the products available in the store, such as product name, description, price, and availability.  2. Customers: This field contains information about the customers, such as name, address, contact details, and purchase history.  3

