### Making a Connection with MongoClient

The first step when working with PyMongo is to create a [MongoClient](https://pymongo.readthedocs.io/en/stable/api/pymongo/mongo_client.html#pymongo.mongo_client.MongoClient) to the running mongod instance. Doing so is easy:

```
from pymongo import MongoClient
client = MongoClient()
```

The above code will connect on the default host and port. We can also specify the host and port explicitly, as follows:

```
client = MongoClient("localhost", 27017)
```

Or use the MongoDB URI format:

```
client = MongoClient("mongodb://localhost:27017/")
```

### Links

* [PyMongo Documentation Homepage](https://pymongo.readthedocs.io/en/stable/)