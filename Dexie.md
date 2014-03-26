Dexie is the only class that are exported to the window object. Using an instance of Dexie, you can reach all the rest of the API.

### Syntax

    var db = new Dexie(dbName);
    db.version(1).stores({storeName: "primKey,index1,index2,..."};
    db.open();

### Parameters
<table>
<tr><td>dbName : String</td><td>Database name</td></tr>
</table>

### Return Value

[Dexie](Dexie)

### Sample

    var db = new Dexie("MyDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.on("populate", function(transaction){
        // In case database needs to be created, populate it with ground data:
        transaction.friends.add({name: "Josephine", age: 21, isCloseFriend: true});
    });
    db.open().catch(function(e){
        console.error(e);
    }); 

    // Now you can start interacting with the database. Don't need wait for open() to complete.
    db.friends.where("isCloseFriend").equals(true).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    }).then(function(){
        console.log("Successfully finished searching for close friends");
    }).catch(function(e) {
        console.error(e);
    });

### Methods

#### [version()](Dexie.version)
Specify the database schema (object stores and indexes) for a certain version.

#### [on()](Dexie.on)
Subscribe to events

#### [ready()](Dexie.ready)
Subscribe to the ready event.

#### [error()](Dexie.error)
Subscribe to the error event.

#### [open()](Dexie.open)
Open database and make it start functioning.

#### [transaction()](Dexie.transaction)
Start a database transaction

#### [close()](Dexie.close)
Close the database

#### [delete()](Dexie.delete)
Delete the database
