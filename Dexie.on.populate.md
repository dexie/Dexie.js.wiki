### Syntax

    db.on("populate", function (transaction) {});

### Parameters
<table>
<tr><td>transaction: <a href="Transaction">Transaction</a></td><td>Transaction object to work with</td></tr>
</table>

### Description

The populate event occurs only once in a database' lifetime - in case the database was not present on the client when db.open() was called, and the object stores was needed to be created.

When upgrading database, on("populate") will NOT be called since it was already called before when database was created in the previous version. In case you change the code that subscribes to the populate event between versions, you should add an upgrade function to the new version that upgrades earlier populated data.

The populate event is fired during an onupgradeneeded event and before db.open() has been successfully committed. In case an exception is thrown or an error event happens during the populate event, the entire database creation will be aborted and db.open() will fail.

### Sample

    var db = new Dexie("MyDB");
    db.version(1).stores({friends: "id++,name,gender"});
    db.on("populate", function(trans) {
        trans.table("friends").add({name: "Josephina", gender: "unisex"});
    };
    db.open();

### Limitations

The transaction instance given to callback is an upgrade transaction and as all IndexedDB transactions, it will commit as soon as you stop using it. This means that if you call other async APIs, such as ajax calls or setTimeout(), the transaction object will automatically commit and you cannot continue populate data using that transaction.

However, a subscriber must NOT use the Transaction instance to populate data. It can create new transactions as well, or use [db.table()](Dexie.table()) method to access the database. HOWEVER! (And this is important), if doing that, the framework wont wait for your code to finish - instead it will continue opening the database and then execute your callback code AFTER database has successfully opened and the given transaction object is already committed.

#### Ajax Populate Sample

    var db = new Dexie('someDB');
    db.version(1).stores({someTable: "++id,someIndex"});

    db.on('populate', function (transaction) {

        // Instead of using given transaction, let's subscribe
        // to the on('ready') event where it's legal to call other asynchronic API:s
        // and still let the framework wait for those calls to complete.

        db.on('ready', function() {
            // on('ready') event will fire when database is open but before any other queued operations
            // start executing.
            // By returning a Promise in this event,
            // the framework will wait until promise completes before
            // resuming any queued database operations.
            return new Dexie.Promise(function (resolve, reject) {
                $.ajax(url, {
                    type: 'get',
                    dataType: 'json',
                    error: function (xhr, textStatus) {
                        // If error occur, reject our promise. 
                        // This will make callers of db.open() fail.
                        reject(textStatus);
                        // Also delete the database since it would otherwise
                        // just contain an empty database with no populated data.
                        // If not deleting DB here, on('populate') would never fire again.
                        db.delete(); 
                    },
                    success: function (data) {
                        db.transaction('rw', db.someTable, function (someTable) {
                            data.someInitArrayOfObjects.forEach(function (item) {
                                someTable.add(item);
                            });
                        });
                    }
                });
            });
        });
    });

    db.open(); // Will resolve when data is fully populated (or fail if error)

    // Following operation will be queued until we're finished populating data:
    db.someTable.each(function (obj) {
        // When we come here, data is fully populated and we can log all objects.
        console.log(JSON.stringify(obj));
    });

### See Also

[The Populate Event](Design#the-populate-event)
