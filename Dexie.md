### Syntax

`var db = new Dexie("MyDatabase");`

### Return Value

Dexie

### Parameters
<table><tr><td> _Parameter _</td><td>_Type_</td><td>_Description_</td><tr>
<tr><td>dbName</td><td>String</td><td>Database name</td></tr>
</table>

### Sample

    var db = new Dexie("MyDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.error(function(e) { console.error(e); }); // In case open() fails, log the error.
    db.on("populate", function(transaction){
        // In case database needs to be created, populate it with ground data:
        transaction.friends.add({name: "Josephine", age: 21, isCloseFriend: true});
    });
    db.open(); // At this point, the interaction with indexedDB starts happening.

    // Now you can start interacting with the database. Don't worry waiting for db.ready().
    db.friends.where("isCloseFriend").equals(true).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    }).then(function(){
        console.log("Successfully finished searching for close friends");
    }).catch(function(e) {
        console.error(e);
    });

### Methods

#### [version(verNo)](Dexie.version)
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
