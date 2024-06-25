# Connect to MongoDB, Insert and Display Records

```
from pymongo import MongoClient

try:
	myclient = MongoClient("mongodb://localhost:27017/")
	print("Connected successfully!!!")
except:
	print("Could not connect to MongoDB")

db = myclient["mydatabase"]

mycollection = db["students"]

student_rec1 = {
		"name":"John Smith",
		"rollno":34,
		"address":"47 North Street Delhi"
		}
student_rec2 = {
		"name":"Max Earl",
		"rollno":56,
		"address":"23 Park Street Delhi"
		}

student_id1 = mycollection.insert_one(student_rec1)
student_id2 = mycollection.insert_one(student_rec2)

print("Data inserted with student ids",student_id1," ",student_id2)

cursor = collection.find()
for record in cursor:
	print(record)
```


# Connect to a MongoDB Cluster
```
from pymongo.mongo_client import MongoClient
from pymongo.server_api import ServerApi

uri = "mongodb+srv://nghaznavi:arHmZuANbqpJdioN@cluster.2amxxdo.mongodb.net/?retryWrites=true&w=majority&appName=Cluster"

# Create a new client and connect to the server
client = MongoClient(uri, server_api=ServerApi('1'))

# Send a ping to confirm a successful connection
try:
    client.admin.command('ping')
    print("Pinged your deployment. You successfully connected to MongoDB!")
except Exception as e:
    print(e)
```

# Links

* [fivetran MongoDB Replication HOWTO](https://www.fivetran.com/learn/mongodb-database-replication)
* [MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
* [Create and Query a Time Series Collection](https://www.mongodb.com/docs/manual/core/timeseries/timeseries-procedures/#std-label-timeseries-create-query-procedures)
* [Analyze Time-Series Data with Python and MongoDB Using PyMongoArrow and Pandas](https://www.mongodb.com/developer/products/mongodb/time-series-data-pymongoarrow/)
