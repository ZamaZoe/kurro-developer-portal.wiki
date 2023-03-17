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



# Flask-Smorest API Pagination
Flask-Smorest provides built-in support for API pagination, making it easy to implement pagination for your API endpoints.

To enable pagination, you can use the paginate decorator provided by Flask-Smorest. This decorator takes two arguments:

page_argument_name: The name of the query parameter used to specify the current page. The default value is 'page'.
page_size_argument_name: The name of the query parameter used to specify the number of items per page. The default value is 'page_size'.
Here is an example of how to use the paginate decorator:

python
Copy code
from flask_smorest import Api, Blueprint, paginate

bp = Blueprint('users', 'users')

@bp.route('/users')
@paginate(page_argument_name='page_number', page_size_argument_name='page_size')
def get_users():
    # Get the current page and page size from the query parameters
    page = request.args.get('page_number', 1, type=int)
    page_size = request.args.get('page_size', 10, type=int)

    # Query the database for the users on the current page
    users = User.query.paginate(page, page_size)

    # Return the paginated results
    return users.items
In this example, we define a route for getting a list of users, and we use the paginate decorator to enable pagination. We also specify custom names for the page and page size query parameters.

Inside the view function, we get the current page and page size from the query parameters using the request.args.get method. We then query the database for the users on the current page using the paginate method provided by SQLAlchemy.

Finally, we return the items attribute of the users object, which contains the users on the current page.

With this setup, clients can make requests to the /users endpoint with optional query parameters page_number and page_size, and receive a paginated response containing the appropriate users.



# Flask-Smorest, SQLAlchemy and pagination
Flask-Smorest is an extension for Flask that simplifies the creation of RESTful APIs. SQLAlchemy is a Python ORM (Object-Relational Mapping) library that provides a high-level interface for interacting with databases. Pagination is the process of breaking up a large set of data into smaller chunks, or pages, to make it more manageable.

To implement pagination with Flask-Smorest and SQLAlchemy, you can use the paginate method provided by SQLAlchemy. This method takes two arguments: the page number and the number of items per page.

Here is an example code snippet:

python
Copy code
```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_smorest import Api, Blueprint
from sqlalchemy.orm import load_only

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'your-database-uri'
db = SQLAlchemy(app)
api = Api(app)

bp = Blueprint(
    'your-endpoint', __name__,
    url_prefix='/your-endpoint'
)

class YourModel(db.Model):
    __tablename__ = 'your_table'

    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String)
    # add more columns as needed

@bp.route('/')
class YourEndpoint(MethodView):
    @api.response(200, 'Success')
    @api.paginate(page=1, per_page=10)
    def get(self):
        query = YourModel.query.options(load_only('id', 'name')) # select only id and name
        return query
```
In the example above, we define a Flask-Smorest blueprint for our endpoint and define our model YourModel. We then define a GET method for our endpoint, which uses the api.paginate decorator to enable pagination. We use the load_only method from SQLAlchemy to select only the columns we need, which can improve performance.

To test the pagination, you can make a GET request to /your-endpoint?page=1&per_page=10. This will return the first 10 items from the query. To get the next page, you can make a GET request to /your-endpoint?page=2&per_page=10, and so on.


Flask-Smorest, app.config and pagination
Flask-Smorest is an extension for Flask that simplifies the creation of RESTful APIs. app.config is a Flask application instance attribute that allows you to store configuration variables for your Flask app. Pagination is the process of breaking up a large set of data into smaller chunks, or pages, to make it more manageable.

To implement pagination with Flask-Smorest, you can use the @api.paginate decorator provided by Flask-Smorest. This decorator takes two arguments: page and per_page, which determine the current page number and the number of items per page, respectively. You can also use the app.config attribute to store configuration variables for pagination, such as the default number of items per page.

Here's an example code snippet that demonstrates how to use the @api.paginate decorator and app.config to implement pagination in your Flask-Smorest API:

python
Copy code
from flask import Flask
from flask_smorest import Api

app = Flask(__name__)
app.config['API_TITLE'] = 'My Awesome API'
app.config['API_VERSION'] = '1.0.0'
app.config['DEFAULT_PER_PAGE'] = 10
api = Api(app)

@api.route('/my-endpoint')
class MyEndpoint:
    @api.paginate(page=1, per_page=app.config['DEFAULT_PER_PAGE'])
    def get(self):
        # Query your data here
        data = [
            {'id': 1, 'name': 'John'},
            {'id': 2, 'name': 'Jane'},
            {'id': 3, 'name': 'Bob'},
            {'id': 4, 'name': 'Alice'},
            # add more data as needed
        ]
        
        # Calculate the total number of pages
        total_pages = len(data) // app.config['DEFAULT_PER_PAGE'] + 1
        
        # Return the paginated data along with metadata
        return {
            'data': data,
            'page': 1,
            'per_page': app.config['DEFAULT_PER_PAGE'],
            'total_pages': total_pages
        }
In this example, we define a Flask-Smorest API endpoint using the @api.route decorator. We then use the @api.paginate decorator to enable pagination for the GET method. We pass the page argument to set the current page number to 1, and we pass the per_page argument to set the number of items per page to the default value stored in app.config['DEFAULT_PER_PAGE'].

In the GET method, we query our data and store it in the data variable. We then calculate the total number of pages based on the length of the data and the default number of items per page. Finally, we return the paginated data along with metadata about the pagination, such as the current page number, the number of items per page, and the total number of pages.

# Flask application instance
In Flask, the Flask class represents a Flask application. When you create a new Flask application, you create an instance of the Flask class, which can be used to define routes, handle requests, and manage the application's configuration.

Here's an example of how to create a Flask application instance:

python
Copy code
from flask import Flask

app = Flask(__name__)
In this example, we create a new Flask application instance and assign it to the app variable. The __name__ argument is used to determine the application's name and is typically set to the name of the module in which the Flask application is defined.

Once you have created a Flask application instance, you can define routes and views using the @app.route decorator. For example, to define a route that returns a simple "Hello, World!" message, you can use the following code:

python
Copy code
@app.route('/')
def hello():
    return 'Hello, World!'
This code defines a route for the root URL ("/") of the application and maps it to a function named hello(). When a user visits the root URL of the application, Flask calls the hello() function and returns its output ("Hello, World!").

You can also use the app instance to manage the application's configuration using the app.config attribute. For example, to set the application's secret key, you can use the following code:


# Flask-Smorest is a Flask extension that helps you quickly build REST APIs with Flask and Flask-SQLAlchemy. 

is designed to make it easier to document and test your APIs with Swagger UI, and also includes built-in support for pagination.

Here are the steps to implement pagination with Flask-Smorest, SQLAlchemy, and Swagger UI:

Define your SQLAlchemy model and database connection as you normally would with Flask-SQLAlchemy.

Define a schema for your model using flask_marshmallow, which is included with Flask-Smorest.

Use the Page class from flask_smorest.pagination to handle pagination, and create a method that returns paginated data from the database.

Define a GET route for your endpoint using the @smorest.route() decorator from Flask-Smorest, and use the PageSchema from flask_smorest.pagination to define the schema for the paginated response.

Register your endpoint with Swagger UI using the @smorest.as_schema() decorator.

Here is an example implementation of pagination with Flask-Smorest, SQLAlchemy, and Swagger UI:

python
Copy code
from flask import Flask
from flask_smorest import Api, Blueprint
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow
from flask_smorest.pagination import Page, PageSchema

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://user:password@localhost/mydatabase'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)
ma = Marshmallow(app)
api = Api(app)

# Define the SQLAlchemy model
class MyModel(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(50))

# Define the schema for the model
class MyModelSchema(ma.SQLAlchemyAutoSchema):
    class Meta:
        model = MyModel

# Define the pagination schema
class MyModelPageSchema(PageSchema):
    data = ma.Nested(MyModelSchema, many=True)

# Define the endpoint
bp = Blueprint('api', __name__, url_prefix='/api')
@api.register_blueprint(bp)
class MyModelResource:
    @smorest.route('/', methods=['GET'])
    @smorest.pagination(Page=MyModelPageSchema)
    @smorest.as_schema(MyModelPageSchema)
    def get(self):
        page = request.args.get('page', default=1, type=int)
        per_page = request.args.get('per_page', default=10, type=int)

# Flask-Smorest with SQLAlchemy, swagger-ui and pagination
Flask-Smorest is a Flask extension that provides a simple and efficient way to document and test your RESTful APIs using the OpenAPI specification. SQLAlchemy is a Python library that provides a way to interact with SQL databases using Python. swagger-ui is a user-friendly interface that allows developers to easily explore and test APIs. Pagination is a technique used to split large amounts of data into smaller, more manageable chunks.

To use Flask-Smorest with SQLAlchemy, swagger-ui and pagination, you can follow these steps:

Install the required packages:

Copy code
pip install flask-smorest SQLAlchemy
Additionally, you will also need to install the following packages for pagination and swagger-ui:

Copy code
pip install flask-paginate flask-swagger-ui
Initialize your Flask app and SQLAlchemy instance:

python
Copy code
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from flask_paginate import Pagination
from flask_smorest import Api

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'your_database_uri_here'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)
pagination = Pagination(app, db)
api = Api(app)
Create your SQLAlchemy models:

scss
Copy code
class User(db.Model):
    __tablename__ = 'users'
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(50))
    email = db.Column(db.String(120))

    def __repr__(self):
        return f'<User {self.name}>'
Create a schema using Flask-Smorest:

javascript
Copy code
from marshmallow import Schema, fields

class UserSchema(Schema):
    id = fields.Integer()
    name = fields.String()
    email = fields.String()
Define your API endpoints using Flask-Smorest:

python
Copy code
from flask_smorest import Blueprint

users_bp = Blueprint('users', 'users', url_prefix='/users')

@users_bp.route('')
class Users(Resource):
    @users_bp.arguments(UserSchema(many=True))
    @users_bp.paginate(PageSchema())
    def get(self, args, pagination_parameters):
        query = User.query
        page = pagination_parameters.page
        per_page = pagination_parameters.page_size
        return pagination.paginate(query, page=page, per_page=per_page)

    @users_bp.arguments(UserSchema)
    def post(self, args):
        user = User(**args)
        db.session.add(user)
        db.session.commit()
        return {'id': user.id}, 201
Add swagger-ui to your Flask app:

python
Copy code
from flask_swagger_ui import get_swaggerui_blueprint

SWAGGER_URL = '/api/docs'
API_URL = '/openapi.json'

swaggerui_blueprint = get_swaggerui_blueprint(
    SWAGGER_URL,
    API_URL,
    config={
        'app_name': "My App"
    }
)

app.register_blueprint(swaggerui_blueprint, url_prefix=SWAGGER_URL)
Finally, run your Flask app:

markdown
Copy code
if __name__ == '__main__':
    app.run()
This example demonstrates how to use Flask-Smorest with SQLAlchemy, pagination, and swagger-ui to create a simple API for managing users. You can customize this example to fit your specific use case.