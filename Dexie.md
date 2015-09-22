Dexie is the main class of Dexie.js. See also [Dexie API Reference](API Reference).

Dexie serves both as a class and as the module namespace. As class, it presents an indexedDB database connection.

### Syntax
```js
var db = new Dexie (databaseName);
```
or:
```js
var db = new Dexie (databaseName, {addons: Array<Function> });
```

### Parameters
<table>
<tr><td>dbName : String</td><td>Database name</tdAPIr>
<tr><td>options: Object (optional)</td><td>Options</td></tr>
</table>

### Options

<table>
<tr><td>addons: Array&lt;DexieAddon&gt;</td><td>Explicitely define the addons to activate for this db instance</td></tr>
</table>

If the 'addons' option is omitted, it will default to the value of [Dexie.addons](Dexie.addons).

### Return Value

[Dexie](Dexie)

### Sample

```js
// Declare db instance
var db = new Dexie("MyDatabase");

// Define Database Schema
db.version(1).stores({
    friends: "++id, name, age, isCloseFriend",
    notes: "++id, title, date"
});

// Open Database
db.open(); 

// Interact With Database
db.transaction('rw', db.friends, db.notes, function () {

    // Let's add some data to db:
    db.friends.add({name: 'Camilla', age: 25, isCloseFriend: 1 });
    db.friends.add({name: 'Ban Ki-moon', age: 70, isCloseFriend: 0 });
    db.notes.add({title: 'Shop tomorrow', date: new Date(), items: ['milk', 'butter']});

    // Let's query the db
    db.friends.where('isCloseFriend').equals(1).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    });
    db.notes.where('title').startsWithIgnoreCase ('shop').each (function(note) {
        console.log("Found shopping note: " + JSON.stringify(note));
    });

}).catch(function(err) {

    // Catch any error event or exception and log it:
    console.error(err.stack || err);

});
```

### Sample: Instanciate a Dexie with custom addon
```js

function myForEachAddon(db) {
   db.Collection.prototype.forEach = db.Collection.each;
}

var db = new Dexie('dbname', {addons: [myForEachAddon]});
```

### Note to addons

If including Dexie using vanilla &lt;script&gt; includes, included addons will register themselves to [Dexie.addons](Dexie.addons) and be activated automatically for all instances of Dexie.

If including Dexie as a AMD or CommonJS module, modules will not register themselves automatically. 

When using a module loader:
```js
require(['Dexie','Dexie.Observable','Dexie.Syncable'], function (Dexie, dexieObservable, dexieSyncable) {
    var db1 = new Dexie('dbname', {
        addons: [dexieObservable, dexieSyncable] // Always specify explicitely wich addons to include
    });
    var db2 = new Dexie('dbname'); // No addons will be active even though they were required.
});
```

But when using script includes:
```html
<script src="Dexie.js"></script>
<script src="Dexie.Observable.js"></script>
<script src="Dexie.Syncable.js"></script>
<script>
    var db1 = new Dexie('dbname'); // db1 will have the addons activated automatically
    var db2 = new Dexie('dbname', {addons: []}); // db2 will not have any addon activated
</script>
```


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

#### [backendDB()](Dexie.backendDB())
Returns the native IDBDatabase instance.

#### [vip()](Dexie.vip())
Enable on('ready') subscribers to use db before open() is complete.

### Properties

#### [name](Dexie.name)
The database name.

#### [&#91;table&#93;](Dexie.[table])
Each object store defined in [version().stores()](Version.stores()) gets a [WriteableTable](WriteableTable) instance named by the object store.

#### [tables](Dexie.tables)
Javascript Array containing all Table instances.

#### [verno](Dexie.verno)
Version of current database

#### Static Methods

#### [Dexie.defineClass()](Dexie.defineClass())
Creates a function and populates its prototype with given structure.

#### [Dexie.delete()](Dexie.delete())
Delete a database.

#### [Dexie.exists()](Dexie.exists())
Detect whether a database with the given name exists.

#### [Dexie.getDatabaseNames()](Dexie.getDatabaseNames())
List all database names at current origin.

#### [Dexie.derive()](Dexie.derive())
Fixes the prototype chain for OOP inheritance.

#### [Dexie.extend()](Dexie.extend())
Set given additional properties into given object.

#### [Dexie.override()](Dexie.override())
Override existing method and be able to call the original method.

#### [Dexie.events()](Dexie.events())
Create a set of events to subscribe to and fire.

#### [Dexie.getByKeyPath()](Dexie.getByKeyPath())
Retrieve a property from an object given a key path.

#### [Dexie.setByKeyPath()](Dexie.setByKeyPath())
Modify a property in an object given a key path and value.

#### [Dexie.delByKeyPath()](Dexie.delByKeyPath())
Delete a property from an object given a key path.

#### [Dexie.shallowClone()](Dexie.shallowClone())
Shallow clones an object.

#### [Dexie.deepClone()](Dexie.deepClone())
Deep clones an object.

#### [Dexie.fakeAutoComplete()](Dexie.fakeAutoComplete())
Helps IDE know how you will call your callback.

### Static Properties

#### [addons](Dexie.addons)
Array of extended constructors.

#### [version](Dexie.version)
Contains the version number of Dexie.