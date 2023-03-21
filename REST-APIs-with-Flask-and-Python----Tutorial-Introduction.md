# Introduction 

Welcome to Kurro Stores REST API with Flask and Python Tutorial.

This tutorial teaches developers with intermediate skills how to quickly and efficiently build professional REST (Representational State Transfer) APIs with **Flask**, **Docker**, **Flask-Smorest**, and **Flask-SQLAlchemy**. 

## Prerequisite
### Before you begin this tutorial, you must meet the following minimum requirements:
* Python or any basic programming experience in any programming language. 
* Absolute beginners may wish to take the beginner python tutorial provided in this site [Python Tutorial - with CheetSheets](https://ladivinefreelancewriters.wordpress.com/python-programming-tutorial/), then transition to this tutorial afterward.
* This tutorial uses completely free software packages; you are not required to purchase any subscriptions for paying customers.  

## Who this course is for:
* Students wanting to extend the capabilities of mobile and web applications by using server-side technologies.
* Software developers looking to expand their skill-set by learning to develop professional grade REST APIs.
* Those seeking to learn Python while specifically catering to web services.

## What you’ll learn
* Connect web or mobile applications to databases and servers via REST APIs
* Create secure and reliable REST APIs which include authentication, deployments, and database migrations
* Understand the different layers of a web server and how web applications interact with each other
* Handle seamless user authentication with advanced features like token refresh
* Handle log-outs and prevent abuse in your REST APIs with JWT blacklisting
* Develop professional-grade REST APIs with expert instruction
* Optimize performance of your REST APIs using task queues and background workers

## Tutorial Outline
This tutorial will guide you in creating simple, intermediate, and advanced REST APIs; It follows an incrementally and sequential structure; yet independent, allowing you to start with any section you like.

### Here's the tutorial outline: 
1. Build a simple REST API
This part will teach you how to build a basic API and run it using Docker
2. Add Flask-Smorest Extension to help build flask easily. 
3. Migrate the project to SQL Alchemy Database.
4. Add User Authentication with Flask JWT-Extended.
5. Test the API using Postman/ Insomnia clients.
6. Produce Documentation using Swagger UI.
7. Perform Database Migration - to prepare for the API Deployment
8. Share Your Code using GitHub.
9. Deploy the API to the live network using Render.com

## Definitions
Before we dive into this tutorial, let us get an understanding of what is a REST, Flask, Flask-Smorest API

### What is REST API
A REST (Representational State Transfer) API (Application Programming Interface) is a type of web API that uses HTTP requests to perform data operations and exchange data between client and server. It is a set of rules and principles for building web services that allow communication between different systems over the internet. REST APIs are designed to be simple and efficient, making use of HTTP methods like GET, POST, PUT, and DELETE to interact with resources (data entities) represented by URIs (Uniform Resource Identifiers).

REST APIs are stateless, meaning that the server does not store any session information about the client. Instead, each request sent by the client contains all the necessary information to complete the request. This makes REST APIs highly scalable and easy to cache, as they can be processed quickly and efficiently by web servers and other infrastructure components.

### What is a Flask Stores REST API
is a web application programming interface (API) built using Flask, a popular Python web framework, which allows users to interact with a database of stores using RESTful principles.

REST (Representational State Transfer) is a style of web architecture that utilizes HTTP requests to access and manipulate resources, such as data stored in a database. In the case of a Flask Stores REST API, the data store might be a database, file system, or any other type of persistent data storage. The API provides a set of endpoints (URLs) that map to specific resources in the data store, and clients can use HTTP methods such as GET, POST, PUT, and DELETE to interact with these endpoints and perform various CRUD (create, read, update, delete) operations.

To interact with the Flask Stores REST API, users can send HTTP requests to specific endpoints defined in the API, such as ```/stores``` to retrieve a list of all stores, or ````/stores/string:name/items```` to retrieve a list of items associated with a specific store. The API then responds with data formatted in a specified way, such as JSON.

*For example, Kurro Flask Stores REST API is a store-related website that allow customers to add stores and items. The API provides endpoints for retrieving stores and items information, adding items to a shopping cart, and checking out, among other operations. Other applications could also use the API to perform tasks such as inventory management or order tracking.*

**Note: make these steps clickable**

####  To get you set up, follow this link [Getting Set Up](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference)



## Tutorial Outline
This tutorial will guide you in creating simple, intermediate, and advanced REST APIs; It follows an incrementally and sequential structure; yet independent, allowing you to start with any section you like.

### Here's the tutorial outline: 
1. Build a simple REST API
This part will teach you how to build a basic API and run it using Docker
2. Add Flask-Smorest Extension to help build flask easily. 
3. Migrate the project to SQL Alchemy Database.
4. Add User Authentication with Flask JWT-Extended.
5. Test the API using Postman/ Insomnia clients.
6. Produce Documentation using Swagger UI.
7. Perform Database Migration - to prepare for the API Deployment
8. Share Your Code using GitHub.
9. Deploy the API to the live network using Render.com

## Definitions
Before we dive into this tutorial, let us get an understanding of what is a REST, Flask, Flask-Smorest API

### What is REST API
A REST (Representational State Transfer) API (Application Programming Interface) is a type of web API that uses HTTP requests to perform data operations and exchange data between client and server. It is a set of rules and principles for building web services that allow communication between different systems over the internet. REST APIs are designed to be simple and efficient, making use of HTTP methods like GET, POST, PUT, and DELETE to interact with resources (data entities) represented by URIs (Uniform Resource Identifiers).

REST APIs are stateless, meaning that the server does not store any session information about the client. Instead, each request sent by the client contains all the necessary information to complete the request. This makes REST APIs highly scalable and easy to cache, as they can be processed quickly and efficiently by web servers and other infrastructure components.

### What is a Flask Stores REST API
is a web application programming interface (API) built using Flask, a popular Python web framework, which allows users to interact with a database of stores using RESTful principles.

REST (Representational State Transfer) is a style of web architecture that utilizes HTTP requests to access and manipulate resources, such as data stored in a database. In the case of a Flask Stores REST API, the data store might be a database, file system, or any other type of persistent data storage. The API provides a set of endpoints (URLs) that map to specific resources in the data store, and clients can use HTTP methods such as GET, POST, PUT, and DELETE to interact with these endpoints and perform various CRUD (create, read, update, delete) operations.

To interact with the Flask Stores REST API, users can send HTTP requests to specific endpoints defined in the API, such as ```/stores``` to retrieve a list of all stores, or ````/stores/string:name/items```` to retrieve a list of items associated with a specific store. The API then responds with data formatted in a specified way, such as JSON.

*For example, Kurro Flask Stores REST API is a store-related website that allow customers to add stores and items. The API provides endpoints for retrieving stores and items information, adding items to a shopping cart, and checking out, among other operations. Other applications could also use the API to perform tasks such as inventory management or order tracking.*

**Note: make these steps clickable**

####  To get you set up, follow this link [Getting Set Up](https://github.com/ZamaZoe/curro-stores-API-Reference/wiki/Curro-Midrand-API-Reference)


