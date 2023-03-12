
## Overview

Why is an overview important?
Explaining Why
Requirements
Key Concepts
Architecture
Workflow
Diagrams

## Overview


## Getting Started
Why do you need a Getting Started section?
Hello World
Web API Getting Started
Platform API Getting Started



# SQLAlchemy 

SQLAlchemy is an open-source Python library that provides a high-level interface for interacting with relational databases such as MySQL, PostgreSQL, Oracle, and SQLite. It provides an object-relational mapper (ORM) that allows developers to interact with databases in an object-oriented fashion, making it easier to write and maintain database-driven applications. SQLAlchemy also provides a powerful set of tools for creating and manipulating database schemas, as well as a powerful query language for retrieving data from the database.

SQLAlchemy is used by many popular web frameworks such as Django, Flask, and Pyramid. It is also used by many popular web applications such as Reddit, Pinterest, and Instagram.


SQLAlchemy is a great choice for developers who need to interact with databases in a powerful and efficient way. It is also a great choice for developers who need to quickly create and maintain database-driven applications.


# SQLAlchemy in REST API

SQLAlchemy can be used to create a REST API by creating a database model and then using the SQLAlchemy ORM to create a web service that can be used to access and manipulate the data in the database. The web service can then be used to create a REST API that can be used to perform CRUD operations on the data in the database. The SQLAlchemy ORM can also be used to create a web service that can be used to query the database and return the results in a format that can be consumed by a client application.


SQLAlchemy in REST API objects


SQLAlchemy can be used to create objects that represent the data stored in a database. These objects can then be used to create a REST API that allows clients to interact with the data stored in the database. The objects can be used to create endpoints that allow clients to query the database,  create new records, update existing records, and delete records. The objects can also be used to create authentication and authorization mechanisms to ensure that only authorized users can access the data.



# SQLAlchemy models  

SQLAlchemy models are Python classes that are mapped to database tables. They are used to define the structure of the database and to interact with the database. They provide an object-oriented interface to the database, allowing developers to easily create, read, update, and delete data from the database  without having to write SQL queries.

SQLAlchemy in REST API
SQLAlchemy can be used to create a REST API by creating a database model and then using the SQLAlchemy ORM to create a web service that can be used to access and manipulate the data in the database. The web service can then be used to create a REST API that can be used to perform CRUD operations on the data in the database. The SQLAlchemy ORM can also be used to create a web service that can be used to query the database and return the results in a format that can be consumed by a client application.

SQLAlchemy in REST API objects
SQLAlchemy can be used to create objects that represent the data stored in a database. These objects can then be used to create a REST API that allows clients to interact with the data stored in the database. The objects can be used to create endpoints that allow clients to query the database, create new records, update existing records, and delete records. The objects can also be used to create authentication and authorization mechanisms to ensure that only authorized users can access the data.


# Kurro Objects 
The Kurro REST API uses the SQLAlchemy to create a database model and objects representing the data stored in the database. The SQLAlchemy ORM Library also helps map Python classes to database tables and columns and turns Python objects of those classes into specific rows.

The Kurro objects are then used to create endpoints that allow clients to interact with the stored data, query the database, and return the results in a format that a client application can consume. Users can also use these objects to create new records, update existing records, and delete records; they play a significant role in creating authentication and authorization mechanisms to ensure that only official users can access the data.

The phrase records in Kurro API refer to either stores, items, tags, or users.

## Second Opinion
The Kurro Stores REST API uses the SQLAlchemy models to map Python classes to database tables and columns and turn the Python objects of those classes into specific rows. These models provide an object-oriented interface (endpoints) to the database, allowing developers to query the database efficiently, create new records, read, update existing records, and delete data from the database.

Clients can also use Kurro objects to create authentication and authorization mechanisms to ensure only official users can access the data.  


## Objects
The Kurro REST API objects methods are the methods used to interact with the objects in a REST API. These methods include GET, POST, PUT, PATCH, and DELETE. GET is used to retrieve data from the server, POST is used to create new objects, PUT is

### REST API class

A REST API class is a class that provides a set of methods for creating, retrieving, updating, and deleting data from a web service. It is typically used to access and manipulate data from a web service, such as a web application or a mobile application. The class typically provides methods for making HTTP requests, such as GET, POST, PUT, and DELETE, as well as methods for parsing and manipulating the data returned from the web service. 

REST API classes are often used in conjunction with other classes, such as a database class, to provide a complete solution for accessing and manipulating data from a web service. 

### REST API  MethodView class

A REST API MethodView class is a class that is used to create a view for a REST API. It is a subclass of the Flask MethodView class and provides a way to define the methods that will be used to handle requests for a particular endpoint. The class provides methods for handling GET,  POST, PUT, and DELETE requests, as well as other methods for customizing the response. It also provides a way to define the parameters that will be used to process the request. The class can be used to create a view for a single endpoint or multiple endpoints.


### REST API   Blueprints

1. Authentication

Endpoint: /auth

Method: POST

Request Body:

````{````
  ````"username": "username",````
  ````"password": "password"````
````}````

Response:

``{``
  ``"token": "token"``
``}``