**_NOTE: This is an experimental method that may replace [Dexie.transaction()](Dexie.transaction()) in a future version. The difference from [Dexie.transaction()](Dexie.transaction()) is that with this method, you will alwas do db.[table] to access a [Table](Table) instance. With [Dexie.transaction()](Dexie.transaction()) you have to use [Table](Table) instance provided as arguments to your callback._**

### Syntax

    db.transact(mode, table(s), callback);

### Parameters

<table>
<tr><td>mode</td><td>"rw" (readonly) or "r" (readwrite)</td></tr>
<tr><td>table(s)</td><td>Table instances or table names to include in transaction. You may either provide multiple arguments after each other, or you may provide an array of tables. Each argument or array item must be either a <a href="Table">Table</a> instance or a string.</td></tr>
<tr><td>callback</td><td>Function to execute with the transaction. Note that since number of arguments may vary, the callback argument will always be the last argument provided to this method.</td></tr>
</table>

### Return Value

[Promise](Promise) that will resolve when the transaction has committed. It will resolve with the return value of the callback (if any). If transaction fails or is aborted, the promise will reject.

### Description

Starts a transaction.

### Sample

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        friends: "++id,name,isCloseFriend",
        pets: "++id,name,kind"
    });
    db.open(); 
    db.transact("rw", db.friends, db.pets, function() {
        // Since mode is "rw", we can add objects to the object stores
        db.friends.add({name: "Måns", isCloseFriend: 1});
        db.friends.add({name: "Nils", isCloseFriend: 1});
        db.friends.add({name: "Jon", isCloseFriend: 1});
        db.pets.add({name: "Josephina", kind: "dog"});

        // In case you need to access the transaction object, here's an example of that:
        db.currentTransaction.on("abort", function() {
            console.log("Transaction aborted");
        });

        // Since we are in a transaction, we can query the table right away.
        // If this was not in a transaction, we would have to wait for all three add() operations
        // to complete before querying it if we would like to get the latest added data.
        db.friends.where("isCloseFriend").equals(1).each(function(friend){
            console.log("Found close friend: " + friend.name);
            // Any database error event that occur will abort transaction and be sent to the catch() method below.
            // The exact same rule if any exception is thrown what so ever.
        });
    }).catch(function (error) {
        // Log or display the error
        console.error(error);
    });

### Parallell Transactions

It may seem like the current running transaction is a static property ([db.currentTransaction](Dexie.currentTransaction)), and that you could only be able to run one transaction at a time. However, that is not the case. ([db.currentTransaction](Dexie.currentTransaction)) is a Promise-Local Static variabel (as Thread-local Data is working) which means that it will always be working in the context of your transaction and any sub-promises you create in that block, but outside your block and in any other callback or event, the variable will be something else.

To clarify this, here is an example of how to launch three parallell transactions:

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        friends: "++id,name,isCloseFriend",
        pets: "++id,name,kind"
    });
    db.open(); 

    // Transaction 1: 
    db.transact(function('rw', db.pets, function () {
        db.pets.add({name: "Josephina", kind: "dog"});
    });
    // Transaction 2:
    db.transact(function('rw', db.friends, function() {
       db.friends.add({name: "Nils", isCloseFriend: 1});
    });
    // Transaction 3:
    db.transact(function('r', db.friends, db.pets, function() {
        db.friends.toArray(function (friendsArray) {
            // friendsArray may be empty because this transaction runs before Transaction 1 or 2 has
            // completed.
        });
    });

    
