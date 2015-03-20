### 1. Use a good IDE with code completion

By using a good IDE with intelligent autocomplete for javascript, you wont misspell your object stores and you dont need to look at this wiki that much, since your IDE will guide you. Autocomplete works well with Visual Studio 2012/2013 but might work with others as well. 

![Autocomplete with VS2012](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion3.png)


### 2. Catch and log all errors
Never miss any exception. Sometimes it feels like errors are just slipping away. If you subscribe to the global Dexie.Promise.on('error') event, you wont miss any error.

```js
Dexie.Promise.on('error', function(err) {
    // Log to console or show en error indicator somewhere in your GUI...
    console.log("Uncaught error: " + err);
});
```

### 3. Prevent Database from Blocking

If there are several Dexie instances (db connections) towards the same database, a database upgrade or deletion will block until the other connections close. To debug, detect and prevent this, do:
 * If you run unit tests or other code that creates/upgrades/deletes a database frequently,
   don't forget to close the database when done.

```js
// If your database is not meant to be globally alive (for entire window life time),
// make sure to close it when you are done:
function createTempDB() {
   var db = new Dexie("test");
   db.version(1).stores({table1: "primKey, indexedProp1, indexedProp2"});
   db.open();

   db.table1.put({primKey: 1, indexedProp1: "Hello", indexedProp2: "World!"})
     .then(function(){
       return db.table1.get(1);
   }).then (function (item) {
       return db.table1.delete(1);
   }).finally(function() {
       db.close(); // Close or delete database before connection goes out of scope.
   });
}
```

 * Listen to db.on('blocked', ...) to detect a blocking situation.

```js
// If you suspect database is being blocked, add the following code:
db.on('blocked', function () {
    debugger; // Make sure you get notified if database is blocked!
    // In production code, you may notify user via GUI to shut down 
    // other tabs or browsers that may keep the database blocked.
    // But better is to make sure that situation never occur
    // (by always closing a db before leaving the local db var 
    //  to garbage collection)
});
```

### 4. You don't have to wait for db.open() to complete.
Once db.open() has been called you can start using it. Any operation will be queued until the database becomes open or fails. If open() fails, your db operation will fail with the same error - so you wont miss it!

### 5. Use transaction() blocks wherever you gonna make more than one operation
Whenever you are going to do more than a single operation on your database in a sequence, use a transaction. This will not only encapsulate your changes into an atomic operation, but also optimize your code! Internally, non-transactional operations also use a transaction but it is only used in the single operation, so if you surround your code withing a transaction, you will perform less costly operations in total.

Using transactions gives you the following benefits:

* Robustness: If any error occur, transaction will be rolled back!
* Simpler code: You may do all operations sequencially - they get queued on the transaction.
* One single line to catch them all - exceptions, errors wherever they occur.
* Faster execution
* Remember that a browser can close down at any moment. Think about what would happen if the user closes the browser somewhere between your operations. Would that lead to an invalid state? If so, use a transaction - that will make all operations abort if browser is closed between operations.

Here is how you enter a transaction block:

```js
db.transaction("rw", db.friends, db.pets, function() {
    db.friends.add({name: "Måns", isCloseFriend: 1});
    db.friends.add({name: "Nils", isCloseFriend: 1});
    db.friends.add({name: "Jon", isCloseFriend: 1});
    db.pets.add({name: "Josephina", kind: "dog"});

    // Since we are in a transaction, we can query the table right away.
    // If this was not in a transaction, we would have to wait for all three
    // add() operations to complete before querying it if we would like to get
    // the latest added data.
    db.friends.where("isCloseFriend").equals(1).each(function(friend){
        console.log("Found close friend: " + JSON.stringify(friend);
        // Any database error event that occur will abort transaction and
        // be sent to the catch() method below.
        // The exact same rule if any exception is thrown what so ever.
    });
}).catch(function (error) {
    // Log or display the error.
    console.error(error);
    // Notice that when using a transaction, it's enough to catch
    // the transaction Promise instead of each db operation promise.
});
```

Notes:
* `friends` and `pets` are objectStores registered using [Version.stores()](Version.stores()) method.
* `"rw"` should be replaced with `"r"` if you are just going to read from database.
* Also errors occurring in nested callbacks in the block will be catched by the catch() method.

### 6. Rethrow errors if transaction should be aborted

When you catch database operations explicitely for logging purpose, transaction will not abort unless you rethrow the error or return the rejected Promise.

```js
db.transaction("rw", db.friends, function() {
    db.friends.add ({name: "Måns", isCloseFriend: 1})
      .catch(function (error) {
          console.error("Couldnt add Måns to the database");
          // If not rethrowing here, error will be regarded as "handled"
          // and transaction would not abort.
          throw error;
      });
    db.friends.add ({name: "Nils", isCloseFriend: 1});
});
```
If not rethrowing the error, Nils would be successfully added and transaction would commit since the error is regarded as handled when you catch the database operation.

An alternate way of rethrowing the error is to replace `throw error;` with `return Promise.reject(error)`.

### 7. (Optionally:) Declare Classes

When you declare your object stores (`db.version(1).stores({...})`), you only specify nescessary indexes, not all properties. A good practice is to have a more detailed class declaration for your persistant classes. It will help the IDE with autocomplete making life easier for you while coding. Also, it is very good to have a reference somewhere of what properties are actually used on your objects.

There are two different methods available to accomplish this. Use whichever you prefer:

1. [mapToClass()](Table.mapToClass()) - map an existing class to an objectStore
2. [defineClass()](Table.defineClass()) - let Dexie declare a class for you

Whichever method you use, your database will return real instances of your mapped class, so that the expression

```js
(obj instanceof Class)
```
will return true, and you may use any methods declared via

```js
Class.prototype.method = function(){}
```
.

##### Method 1: Use [mapToClass()](Table.mapToClass()) (map existing class)

```js
var db = new Dexie("MyAppDB");

db.version(1).stores({
    folders: "++id,&path",
    files: "++id,filename,extension,folderId"
});

// Folder class
function Folder(path, description) {
    this.path = path;
    this.description = description; 
}
Folder.prototype.save = function () {
    return db.folders.put(this);
}

/// File class
function File(filename, extention, parentFolderId) {
    this.filename = filename;
    this.extention = extention;
    this.folderId = parentFolderId;
}

File.prototype.save = function () {
    return db.files.put(this);
}

db.folders.mapToClass(Folder);
db.files.mapToClass(File);

db.open();
```

##### Method 2: Use [defineClass()](Table.defineClass())

```js
var db = new Dexie("MyAppDB");

db.version(1).stores({
    folders: "++id,&path",
    files: "++id,filename,extension,folderId"
});

var Folder = db.folders.defineClass({
    id: Number,
    path: String,
    description: String
});

Folder.prototype.save = function () {
    return db.folders.put(this);
}

var File = db.files.defineClass({
    id: Number,
    filename: String,
    extension: String,
    folderId: Number,
    tags: [String]
});

File.prototype.save = function () {
    return db.files.put(this);
}

db.open();
```