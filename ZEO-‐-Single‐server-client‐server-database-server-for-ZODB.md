# Client test

```
from ZEO import ClientStorage
from ZODB import DB
import transaction

# Change next line to connect to your ZEO server
addr = 'kronos.example.com', 1975
storage = ClientStorage.ClientStorage(addr)
db = DB(storage)
conn = db.open()
root = conn.root()

# Store some things in the root
root['list'] = ['a', 'b', 1.0, 3]
root['dict'] = {'a':1, 'b':4}

# Commit the transaction
transaction.commit()
```

# Server configuration

* [Server configuration](https://zeo.readthedocs.io/en/latest/server.html)

# Client configuration

* [Client configuration](https://zeo.readthedocs.io/en/latest/clients.html)
# Links

* [ZEO 6.0.0](https://pypi.org/project/ZEO/) - Official documentation
* [ZEO - Single-server client-server database server for ZODB](https://zeo.readthedocs.io/en/latest/#zeo-single-server-client-server-database-server-for-zodb) - Official documentation