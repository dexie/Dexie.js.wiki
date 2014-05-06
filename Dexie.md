Dexie is the only class that are exported to the window object. Using an instance of Dexie, you can reach all the rest of the API.

### Syntax

    var db = new Dexie(dbName);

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

#### [version()](Dexie.version())
Specify the database schema (object stores and indexes) for a certain version.

#### [on()](Dexie.on())
Subscribe to events

#### [open()](Dexie.open())
Open database and make it start functioning.

#### [table()](Dexie.table())
Returns an object store to operate on

#### [transaction()](Dexie.transaction())
Start a database transaction

#### [close()](Dexie.close())
Close the database

#### [delete()](Dexie.delete())
Delete the database

#### [isOpen()](Dexie.isOpen())
Returns true if database is open.

#### [hasFailed()](Dexie.hasFailed())
Returns true if database failed to open.

### Properties

#### [name](Dexie.name)
The database name.

#### [&#91;table&#93;](Dexie.[table])
Each object store defined in [version().stores()](Version.stores()) gets a [WriteableTable](WriteableTable) instance named by the object store.

### Static Properties

#### [addons](Dexie.addons)
Array of extended constructors.

#### [version](Dexie.version)
Contains the version number of Dexie.
