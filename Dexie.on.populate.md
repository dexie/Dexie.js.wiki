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

However, a subscriber may work around this by subscribing to the on('ready') event in which it is possible to execute async code and still make the framework wait for it to finish.

#### Ajax Populate Sample

        var db = new Dexie('someDB');
        db.version(1).stores({ someTable: "++id,someIndex" });

        db.on('populate', function (transaction) {
            console.log("First time initialization");

            // Instead of using given transaction, let's subscribe
            // to the on('ready') event where it's legal to call other asynchronic API:s
            // and still let the framework wait for those calls to complete.

            db.on('ready', function onReady() {
                // on('ready') event will fire when database is open but before any
                // other queued operations start executing.
                // By returning a Promise in this event,
                // the framework will wait until promise completes before
                // resuming any queued database operations.
                return new Dexie.Promise(function (resolve, reject) {
                    $.ajax(url, {
                        type: 'get',
                        dataType: 'json',
                        error: function (xhr, textStatus) {
                            reject(textStatus);
                        },
                        success: resolve
                    });

                    // Make sure to remove us in case db fails and same instance
                    // is being used again to open DB.
                    db.on('ready').unsubscribe(onReady);

                }).then(function (data) {
                    // When ajax request resolves, start populating data and return
                    // the Transaction promise so that db.open() will resolve after this transaction has committed.
                    return db.transaction('rw', db.someTable, function (someTable) {
                        data.someInitArrayOfObjects.forEach(function (item) {
                            someTable.add(item);
                        });
                    });
                }).catch(function (err) {
                    // Ajax error or other error. Reject our promise! This will make db.open() fail as well as any
                    // queued db operation.

                    // Also delete the database since it would otherwise
                    // just contain an empty database with no populated data.
                    // If not deleting DB here, on('populate') would never fire again.

                    db.delete();
                    return Dexie.Promise.reject(err);
                });
            });
        });

        db.open(); // Will resolve when data is fully populated (or fail if error)

        // Following operation will be queued until we're finished populating data:
        db.someTable.each(function (obj) {
            // When we come here, data is fully populated and we can log all objects.
            console.log(JSON.stringify(obj));
        }).then(function () {
            console.log("Finished");
        }).catch(function (error) {
            // In our each() callback above fails, OR db.open() fails due to any reason,
            // including our ajax call failed, this operation will fail and we will get
            // the error here!
            console.error(error.stack || error);
            // Note that we could also have catched it on db.open() but in this sample,
            // we show it here.
        });


### See Also

[The Populate Event](Design#the-populate-event)