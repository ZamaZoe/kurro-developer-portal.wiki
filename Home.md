Welcome to the Kurro-dev-ops wiki!
`print("Hello, world!")`

While not supported natively by markdown, many markdown engines, including the one used by GitHub, will support syntax highlighting. This means that by telling markdown what language you're using inside the code block, it will add colors like an IDE would. While not supported natively by markdown, many markdown engines, including the one used by GitHub, will support syntax highlighting. This means that by telling markdown what language you're using inside the code block, it will add colors like an IDE would.


While not supported natively by markdown, many markdown engines, including the one used by GitHub, will support syntax highlighting. This means that by telling markdown what language you're using inside the code block, it will add colors like an IDE would.

```ruby {
    "name": "string"

    "tags": [
      {
        "name": "string",
        "id": 0
      }
    ],
    "items": [
      {
        "name": "string",
        "price": 0,
        "id": 0
      }
    ],
    "id": 0
  }
  ```

While not supported natively by markdown, many markdown engines, including the one used by GitHub, will support syntax highlighting. This means that by telling markdown what language you're using inside the code block, it will add colors like an IDE would.


``` python @blp.route("/store") # flask methodview to create a class
class StoreList(MethodView):
    @blp.response(200, StoreSchema(many=True))
    def get(self):
        return StoreModel.query.all()

    @blp.arguments(StoreSchema)
    @blp.response(201, StoreSchema)
    def post(cls, store_data):
        store = StoreModel(**store_data)
        try:
            db.session.add(store)
            db.session.commit()
        except IntegrityError:
            abort(
                400,
                message="A store with that name already exists.",
                )
        except SQLAlchemyError:
                abort(500, message="An error occurred creating the store.")
                
        return store
    ```





