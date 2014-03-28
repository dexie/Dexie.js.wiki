### Syntax

    db.transaction(mode, table, [table2], [tableN], ..., callback)

where db is an instance of [Dexie](Dexie)

### Parameters
<table>
<tr><td>mode : String</td><td>"r" = readonly or "rw" = readwrite</td></tr>
<tr><td>table : <a href="Table">Table</a></td><td>Object store to include in transaction. Pick it from db.[tablename]. </td></tr>
<tr><td>table2 : <a href="Table">Table</a></td></td><td> -- " -- </td></tr>
<tr><td>tableN, ... : <a href="Table">Table</a></td><td> -- " -- </td></tr>
<tr><td>callback : Function</td><td>function (table, table2, tableN, ..., transaction) {...}</td></tr>
</table>

### Callback Parameters
<table>
<tr><td>table : <a href="Table">Table</a> or <a href="WriteableTable">WriteableTable</a></td><td>Transaction-based Table to work on. If mode == "rw", the instance will be <a href="WriteableTable">WriteableTable</a>, otherwise <a href="Table">Table</a>.</td></tr>
<tr><td>table2 </td><td> -- " -- </td></tr>
<tr><td>tableN, ... </td><td> -- " -- </td></tr>
<tr><td>transaction : <a href="Transaction">Transaction</a></td><td></td></tr>
</table>


### Return Value

[Promise](Promise)

### Sample

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        friends: "++id,name,isCloseFriend",
        pets: "++id,name,kind"
    });
    db.open(); 

    db.transaction("rw", db.friends, db.pets, function(friends, pets, transaction) {
        // Since mode is "rw", we can add objects to the object stores
        friends.add({name: "Måns", isCloseFriend: true});
        friends.add({name: "Nils", isCloseFriend: true});
        friends.add({name: "Jon", isCloseFriend: true});
        pets.add({name: "Josephina", kind: "dog"});

        // In case you need to access the transaction object, here's an example of that:
        transaction.on("abort", function() {
            console.log("Transaction aborted");
        });

        // Since we are in a transaction, we can query the table right away.
        // If this was not in a transaction, we would have to wait for all three add() operations
        // to complete before querying it if we would like to get the latest added data.
        friends.where("isCloseFriend").equals(true).each(function(friend){
            console.log("Found close friend: " + JSON.stringify(friend);
            // Any database error event that occur will abort transaction and be sent to the catch() method below.
            // The exact same rule if any exception is thrown what so ever.
        });
    }).catch(function (error) {
        // Log or display the error
        console.error(error.stack || error);
    });
