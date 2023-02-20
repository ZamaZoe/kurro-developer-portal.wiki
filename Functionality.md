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
      ``"name": "string",``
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
****id**** | integer | Required | Store id