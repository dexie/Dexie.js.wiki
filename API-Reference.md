### All Classes
* [Collection](Collection)
* [Dexie](Dexie)
* [Promise](Promise)
* [Table](Table)
* [Transaction](Transaction)
* [Version](Version)
* [WhereClause](WhereClause)
* [WriteableCollection](WriteableCollection) extends [Collection](Collection)
* [WriteableTable](WriteableTable) extends [Table](Table)
* [WriteableTransaction](WriteableTransaction) extends [Transaction](Transaction)

### Tutorials

#### Instantiation
    var db = new Dexie("MyDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.error(function(e) { console.error(e); }); // In case open() fails, log the error.
    db.open(); // At this point, the interaction with indexedDB starts happening.

#### Add Items
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: true});

#### Query Items
    db.friends.where("isCloseFriend").equals(true).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("age").between(20, 25).each(function(friend) {
        console.log("Found young friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
        console.log("Found Josephine: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsAnyOf(["Josephine", "Ylva"]).each(function(friend) {
        console.log("Found: " + JSON.stringify(friend));
    });

Full list of query methods: [WhereClause](WhereClause)

Additional query options: [Collection methods](WriteableCollection)

#### Exception Handling Robustness
In the native indexedDB api, you need to do both try..catch AND req.onerror on each and every request if you want to make sure that you react on any error that could occur. With Dexie, in contrary to indexedDB, there is one single way to catch exceptions. You will never need to do try..catch since all errors are fired as Promise/A+ error events. There are however methods that may throw Errors, but only if method is used in a faulty manner, which of course should be handled by correcting your code, not catching the error!

To gain robust error handling, just remember these three things:

1. __Always call db.error(fn)__ to catch errors occurring during db.open()
2. __Always call .catch()__ on any returned Promise.
3. When using transactions, __always use the try() method__.

#### Working With Transactions
Whenever you want to do more than a single operation, you simplify your code by using transactions. To start a transactions, write:

    db.transaction("rw", db.friends, db.pets).try(function(friends, pets){
        // Use the WriteableTable instances friends and pets as you wish
        // Any database error event that occur will abort transaction and be sent to the catch() method below.
        // The exact same rule if any exception is thrown what so ever.
    }).catch(function (error) {
        // Log or display the error
    });

Notes:
* 'friends' and 'pets' are objectStores registered using [version()](Dexie.version) method.
* Replace `"rw"` should be replaced with `"r"` if you are just going to read from friends.
* It is possible to prohibit the transaction from being aborted if you also catch specific errors. (See [Dexie.transaction](Dexie.transaction) ).

By working with transactions, you get the following benefits:
* If modifying database and any error occur, every modification will be rolled back!
* You may do all write operations synchonically without the need to wait for it to finish before starting the next one.
* Not a single error will just slip away - you catch all in the final catch() method - both error events and ordinary exceptions of any kind.

##### Without Transaction
    db.friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: false })
        .then(function () {
            db.friends.add({ name: "Elna", age: 99, isCloseFriend: true })
                .then(function () {
                    db.friends.where("age").above(65).each(function (friend) {
                        console.log("Retired friend: " + friend.name);
                    }).catch(function (error) {
                        console.error(error);
                    });
                }).catch(function (error) {
                    console.error(error);
                });
        }).catch(function (error) {
            console.error(error);
        });

##### With Transaction
    db.transaction("rw", db.friends).try(function (friends) {
        friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: false });
        friends.add({ name: "Elna", age: 99, isCloseFriend: true });
        friends.where("age").above(65).each(function (friend) {
            console.log("Retired friend: " + friend.name);
        });
    }).catch(function (error) {
        console.error(error);
    });
