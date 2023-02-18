* It provides Swagger (with Swagger UI) and other documentations out of the box. It uses the same marshmallow schemas you use for API validation and some simple decorators in your code to generate the documentation.
* Flask-Smorest uses flask_smorest.abort to return error responses instead of manually returning the error JSON and error code.
* Flask-Smorest projects define marshmallow schemas that represent incoming data (for deserialization and validation) and outgoing data (for serialization). It uses these schemas to automatically validate the data and turn Python objects into JSON.


### Adding error handling on creating items and stores
* when we create items and stores, we expect there to be certain items in the JSON body of the request.If those items are missing, the app will return an error 500, which means "Internal Server Error".Instead of that, it's good practice to return an error 400 and a message telling the client what went wrong.
- Here not only we need to validate data exists,
- But also what type of data. Price should be a float, see the example shown in the screenshot below:

![Error Handling](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/handling%20errors.png)
  
 ### The PROPAGATE_EXCEPTIONS
value is used so that when an exception is raised in an extension, it is bubbled up to the main Flask app so you'd see it more easily.

### Adding marshmallow schemas
The marshmallow[1](https://rest-apis-flask.teclado.com/docs/flask_smorest/marshmallow_schemas/#fn-1) library is used to define what data fields we want, and then we can pass incoming data through the validator. We can also go the other way round, and give it a Python object which marshmallow then turns into a dictionary. See the screenshot below:

![marshmallow schemas](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/marshamallow%20schemas.png)

The id field is a string, but it has the dump_only=True argument. This means that when we use marshmallow to validate incoming data, the id field won't be used or expected. However, when we use marshmallow to serialize data to be returned to a client, the id field will be included in the output.

The other fields will be used for both validation and serialization, and since they have the required=True argument, that means that when we do validation if the fields are not present, an error will be raised.

marshmallow will also check the data type with fields.Float and fields.Int.

****As you can see, these are not required=True. I've also taken off the id and store_id fields, because:****

****This schema will only be used for incoming data, and we will never receive an id.****
****We don't want clients to be able to change the store_id of an item. If you wanted to allow this, you can add the store_id field here as well.****

`class ItemUpdateSchema(Schema):`
    `name = fields.Str()`
    `price = fields.Float()`

also for store schema
`class StoreSchema(Schema):`
    `id = fields.Str(dump_only=True)`
    `name = fields.Str(required=True)`

## Validation with marshmallow
Now that we've got our schemas written, let's use them to validate incoming data to our API.
When we use marshmallow for validation with Flask-Smorest, it will inject the validated data into our method for us.

![adding Validation ](https://github.com/ZamaZoe/curro-stores-API-Reference/blob/main/adding%20validation%20marshmallow.png)
## Error handling with Flask-JWT-Extended

There are many things that could go wrong with JWTs:

The JWT may be expired (they don't last forever!)
The JWT may be invalid, such as if the client makes changes to it
A JWT may be required, but none was provided
There's more (we'll look at them in coming lectures!)

JWT Claims and Authorization
JWT claims are extra data we can add to the JWT. For example, we could store in the JWT whether the user whose ID is stored in the JWT is an "administrator" or not.

By doing this, we only have to check the user's permissions once, when we create the JWT, and not every time the user makes a request.

To add a custom claim to a JWT we define a function similar to the error handling functions we wrote in the last lecture:

## Error handling when a fresh token is required
When a fresh token is required but a non-fresh token is provided, we want the Flask app to return a message to that effect. We can do this just as we did with the other Flask-JWT-Extended configurations:

## Error handling duplicate emails
In our UserRegister resource we are checking for duplicate usernames, but we should also check for duplicate emails. Otherwise, if a user tries to sign up with an email that already exists in the database, they'll get an ugly error.

So voilà, we're now sending an email when a user signs up!

But sending an email can take a non-trivial amount of time... Wouldn't it be nice if we could offload the task of sending emails to another process, so that it happens in the background without our API user having to wait?

[Edit this page](https://github.com/tecladocode/rest-apis-flask-python/tree/develop/docs/docs/12_task_queues_emails/02_send_email_user_registration/README.md)



# Expanding Responses 
* Flask-Smorest uses flask_smorest.abort to return error responses instead of manually returning the error JSON and error code.
* Flask-Smorest projects define marshmallow schemas that represent incoming data (for deserialization and validation) and outgoing data (for serialization). It uses these schemas to automatically validate the data and turn Python objects into JSON.
* A small improvement we can do on this is use the abort function from Flask-Smorest, which helps us write these messages and include a bit of extra information too.
* At the moment when we create items and stores, we expect there to be certain items in the JSON body of the request. If those items are missing, the app will return an error 500, which means "Internal Server Error". Instead of that, it's good practice to return an error 400 and a message telling the client what went wrong. To do so, let's inspect the body of the request and see if it contains the data we need. Let's change our create_item() function to this:

### Intergrity Error
### SQLachemyError

* Note here we're catching two different errors, IntegrityError for when a client attempts to create a store with a name that already exists, and SQLAlchemyError for anything else.
* Since the StoreModel's name column is marked as unique=True, then an IntegrityError is raised when we try to insert another row with the same name.
### Get models by ID from the database using SQLAlchemy
Using the model class's query attribute, we have access to two very handy methods:

ItemModel.query.get(item_id) gives us an ItemModel object from the database where the item_id matches the primary key.
ItemModel.query.get_or_404(item_id) does the same, but makes Flask immediately return a "Not Found" message, together with a 404 error code, if no model can be found with that ID in the database.

When we use `.get_or_404()` and nothing is found, this is the response from the API:

`{"code": 404, "status": "Not Found"}`

The status code of this response is also 404.

* We're going to use .get_or_404() repeatedly in our resources!
### Delete models with relationships using cascades

When you delete a model that has a relationship to other models that still exist, the default behavior in SQLAlchemy with PostgreSQL is to raise an error. This is because SQLAlchemy does not want to allow you to accidentally delete data that is still being used by other models.

Let's say you have a Store 1 that has two items, Item 1 and Item 2. If you try to delete Store 1 without first deleting Item 1 and Item 2, SQLAlchemy will raise an error because the items are still related to the store.

This means the items have a Foreign Key that references the store you're trying to delete. If the store actually was deleted, the items have a store ID that references something that doesn't exist.

To fix this, you can use a feature called "cascading deletes". Cascading deletes allow you to specify that when a model is deleted, any related models should also be deleted automatically.

SQLAlchemy makes it easy to add cascades to our models, here's how you might do that!

Let's say you have a Store 1 that has two items, Item 1 and Item 2. If you try to delete Store 1 without first deleting Item 1 and Item 2, SQLAlchemy will raise an error because the items are still related to the store.

This means the items have a Foreign Key that references the store you're trying to delete. If the store actually was deleted, the items have a store ID that references something that doesn't exist.

To fix this, you can use a feature called "cascading deletes". Cascading deletes allow you to specify that when a model is deleted, any related models should also be deleted automatically.

SQLAlchemy makes it easy to add cascades to our models, here's how you might do that!
