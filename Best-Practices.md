### 1. Use a good IDE with code completion

By using a good IDE with intelligent autocomplete for javascript, you wont misspell your object stores and you dont need to look at this wiki that much, since your IDE will guide you. Autocomplete works well with Visual Studio 2012/2013 and IntelliJ 13 but might work with others as well. 

![Autocomplete with VS2012](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion3.png)

### 2. Declare your Dexie instance right away

    // At global scope, do:
    var db = new Dexie("MyAppDB");
    db.version(1).stores({...});
    db.on('error', function(err) { /* handle uncaught errors */ });
    db.open();

You dont need to wait for DOMReady or jQuery(document).ready() before creating your db instance. It's simply not needed.

### 3. Use Dedicated JS-File for your db Instance

Have a JS file where you create your Dexie instance at global scope, define its schema and call db.open(). 

This file will serve as the schema definition of your database.

`appdb.js:`

    var db = new Dexie("MyAppDB");
    db.version(1).stores({
        table1: "...",
        table2: "..."
    });
    db.open();

In case you want to specify schema in more detail, use [Table.defineClass()](Table.defineClass()) to specify all properties including non-indexed ones.

Dont hide your Dexie instance in a function scope and pass it along. There's no need for it. Look at the db instance as a global symbol that your app relies on. This will give you better code completion since your IDE will be able to read tables and methods.

### 4. You don't have to wait for db.open() to complete.
Once db.open() has been called you can start using it. Any operation will be queued until the database becomes open or fails. If open() fails, your db operation will fail with the same error - so you wont miss it!

### 5. Use transaction() blocks wherever you gonna make more than one operation
Whenever you are going to do more than a single operation on your database in a sequence, use a transaction.  Internally, non-transactional operations also use a transaction but it is only used in the single operation, so there's no performance loss when using transactions. When working with transactions you get the following benefits:

* Robustness: If any error occur, transaction will be rolled back!
* Simpler code: You may do all operations sequencially - they get queued on the transaction.
* One single line to catch them all - exceptions, errors wherever they occur.
* Remember that a browser can close down at any moment. Think about what would happen if the user closes the browser somewhere between your operations. Would that lead to an invalid state? If so, use a transaction - that will make all operations abort if browser is closed between operations.

Here is how you enter a transaction block:

    db.transaction("rw", db.friends, db.pets, function() {
        db.friends.add({name: "Måns", isCloseFriend: 1});
        db.friends.add({name: "Nils", isCloseFriend: 1});
        db.friends.add({name: "Jon", isCloseFriend: 1});
        db.pets.add({name: "Josephina", kind: "dog"});

        // Since we are in a transaction, we can query the table right away.
        // If this was not in a transaction, we would have to wait for all three add() operations
        // to complete before querying it if we would like to get the latest added data.
        db.friends.where("isCloseFriend").equals(1).each(function(friend){
            console.log("Found close friend: " + JSON.stringify(friend);
            // Any database error event that occur will abort transaction and be sent to the catch() method below.
            // The exact same rule if any exception is thrown what so ever.
        });
    }).catch(function (error) {
        // Log or display the error
    });

Notes:
* `friends` and `pets` are objectStores registered using [Version.stores()](Version.stores()) method.
* `"rw"` should be replaced with `"r"` if you are just going to read from database.
* Also errors occurring in nested callbacks in the block will be catched by the catch() method.

### 6. Create a Trap for any Uncaught Error or Exception

Before calling db.open(), subscribe to any uncaught error and show it somewhere in your application. That way you will never miss any database exception and you dont need to catch each and every transaction scopes.

    db.on('error', function(err) {
        // Show a red error indicator somewhere in your GUI...
        errorIndicator.log(err);
        $('#errorIndicator').addClass('error').show();
    });

### 7. Declare Your Javascript Classes

When you declare your object stores (`db.version(1).stores({...})`), you only specify nescessary indexes, not all properties. A good practice is to have a more detailed class declaration for your persistant classes. It will help the IDE with autocomplete making life easier for you while coding. Also, it is very good to have a reference somewhere of what properties are actually used on your objects.

There are two different methods available to accomplish this. Use whichever you prefer:

1. [mapToClass()](Table.mapToClass()) - map an existing class to an objectStore
2. [defineClass()](Table.defineClass()) - let Dexie declare a class for you

Whichever method you use, your database will return real instances of your mapped class, so that the expression `(obj instanceof Class)` will return true, and you may use any methods declared via `Class.prototype.method = function(){}`.

##### Method 1: Use [mapToClass()](Table.mapToClass()) (map existing class)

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

##### Method 2: Use [defineClass()](Table.defineClass())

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