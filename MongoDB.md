# Installing MongoDB Community Edition
```
sudo apt-get install gnupg curl
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor
echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] http://repo.mongodb.org/apt/debian bookworm/mongodb-org/7.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```

# Backup a MongoDB Collection
```
$ mongodump -d dev_db -c job_search 
2024-07-12T04:26:10.745-0400	writing dev_db.job_search to dump/dev_db/job_search.bson
2024-07-12T04:26:10.747-0400	done dumping dev_db.job_search (19 documents)
$
```

# Restore a MongoDB Collection
```
$ mongorestore -d prod_db job_search.bson 
2024-07-12T04:30:51.061-0400	checking for collection data in job_search.bson
2024-07-12T04:30:51.061-0400	reading metadata for prod_db.job_search from job_search.metadata.json
2024-07-12T04:30:51.692-0400	restoring prod_db.job_search from job_search.bson
2024-07-12T04:30:51.858-0400	finished restoring prod_db.job_search (19 documents, 0 failures)
2024-07-12T04:30:51.858-0400	no indexes to restore for collection prod_db.job_search
2024-07-12T04:30:51.858-0400	19 document(s) restored successfully. 0 document(s) failed to restore.
$
```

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

# Backup a MongoDB Database
```
mongodump
```

# Query MonngoDb Data by Date
Example:
```
{ "doc_type": "share_found_event", "timestamp": { "$gte": ISODate("2024-09-01T00:00:00Z"), "$lt": ISODate("2024-11-01T00:00:00Z") } }
```
# Links

* [MongoDB Homepage](https://www.mongodb.com/)
* [Hevo MongoDb Replication HOWTO](https://hevodata.com/learn/mongodb-replica-set-config/)
* [MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
* [Create and Query a Time Series Collection](https://www.mongodb.com/docs/manual/core/timeseries/timeseries-procedures/#std-label-timeseries-create-query-procedures)
* [Analyze Time-Series Data with Python and MongoDB Using PyMongoArrow and Pandas](https://www.mongodb.com/developer/products/mongodb/time-series-data-pymongoarrow/)
