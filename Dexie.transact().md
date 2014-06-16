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

### Callback Signature

    function (trans) { }

### Callback Parameters

<table>
<tr><td>trans</td><td><a href="Transaction">Transaction</a> instance</td></tr>
</table>

### Description

Starts a transaction.

### Sample

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        friends: "++id,name,isCloseFriend",
        pets: "++id,name,kind"
    });
    db.open(); 
    db.transact("rw", db.friends, db.pets, function(trans) {
        // Since mode is "rw", we can add objects to the object stores
        db.friends.add({name: "Måns", isCloseFriend: 1});
        db.friends.add({name: "Nils", isCloseFriend: 1});
        db.friends.add({name: "Jon", isCloseFriend: 1});
        db.pets.add({name: "Josephina", kind: "dog"});

        // In case you need to access the transaction object, here's an example of that:
        trans.on("abort", function() {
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
