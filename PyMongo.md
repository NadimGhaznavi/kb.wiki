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

### Getting a Collection

A [collection](https://www.mongodb.com/docs/manual/core/databases-and-collections) is a group of documents stored in MongoDB, and can be thought of as roughly the equivalent of a table in a relational database. Getting a collection in PyMongo works the same as getting a database:

```
collection = db.test_collection
```

or (using dictionary style access):

```
collection = db["test-collection"]
```

An important note about collections (and databases) in MongoDB is that they are created lazily - none of the above commands have actually performed any operations on the MongoDB server. Collections and databases are created when the first document is inserted into them.

### A Document with a Current Timestamp

Data in MongoDB is represented (and stored) using JSON-style documents. In PyMongo we use dictionaries to represent documents. As an example, the following dictionary might be used to represent a blog post:

```
import datetime
post = {
    "author": "Mike",
    "text": "My first blog post!",
    "tags": ["mongodb", "python", "pymongo"],
    "date": datetime.datetime.now(tz=datetime.timezone.utc),
}
```

Note that documents can contain native Python types (like [datetime.datetime](https://docs.python.org/3/library/datetime.html#datetime.datetime) instances) which will be automatically converted to and from the appropriate [BSON](https://bsonspec.org/) types.

### Links

* [PyMongo Documentation Homepage](https://pymongo.readthedocs.io/en/stable/)