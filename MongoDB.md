# Backup a MongoDb Collection
```
$ mongodump -d dev_db -c job_search 
2024-07-12T04:26:10.745-0400	writing dev_db.job_search to dump/dev_db/job_search.bson
2024-07-12T04:26:10.747-0400	done dumping dev_db.job_search (19 documents)
$
```

# Restore a MongoDb Collection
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
# Configure Replication

## Make sure the nodes are accessible to each other.

That's it! Make sure DNS works as well.

## Generate the keys.
This procedure configures two nodes, a master (kermit) anda slave (sally).

As the *root* user on the master node:
```
mkdir -p /etc/mongodb/keys/
openssl rand -base64 756 > /etc/mongodb/keys/mongo-key
chmod 400 /etc/mongodb/keys/mongo-key
chown -R mongodb:mongodb /etc/mongodb
```
Copy the generated key file to all other nodes at the same location i.e. into the  */etc/mongodb/keys* directory.

## Update the Mongo configuration

Edit the */etc/mongod.conf* and update the net > bindIp and Replication settings. A sample is shown below:
```
# mongod.conf
storage:
  dbPath: /var/lib/mongodb

systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

net:
  port: 27017
  bindIp: 192.168.1.7

processManagement:
  timeZoneInfo: /usr/share/zoneinfo

replication:
  replSetName: "replicaset-01"
```

## Restart the server
Restart the MongoDb server to make sure the changes made in the previous step are picked up:
```
systemctl restart mongod
```
## Initiate replication
```
$ mongo

# Backup a MongoDb Database
```
mongodump
```

# Links

* [Hevo MongoDb Replication HOWTO](https://hevodata.com/learn/mongodb-replica-set-config/)
* [MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
* [Create and Query a Time Series Collection](https://www.mongodb.com/docs/manual/core/timeseries/timeseries-procedures/#std-label-timeseries-create-query-procedures)
* [Analyze Time-Series Data with Python and MongoDB Using PyMongoArrow and Pandas](https://www.mongodb.com/developer/products/mongodb/time-series-data-pymongoarrow/)
