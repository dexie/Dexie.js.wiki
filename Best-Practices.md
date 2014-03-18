### Use a good IDE with code completion
With good autocomplete features you dont need to look at this wiki since your IDE will guide you. Also, you wont misspell any store name and query building will be easy as piece of cake.

Autocomplete works well with the following IDEs (might work with others as well):

* Visual Studio 2012 +
* IntelliJ 13 +


    var db = new Dexie("TestDB");
    
    db.version(1).stores({
        pets: "++id,first,last,&username,*&email,*pets",
        friends: "++id,name,age,isCloseFriend"
    });


![Autocomplete with VS2012](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion2.png)

### Declare your Dexie instance right away
Dont wait for DOMReady or document.onload event before creating your db instance! It's simply not needed.

### Declare your Dexie instance globally
Have a JS file where you create your Dexie instance, define its schema and call db.open()
`appdb.js:`
    var db = new Dexie("MyAppDB");
    db.version(1).stores({
        table1: "...",
        table2: "..."
    });
    db.open();

Dont hide you Dexie instance in a function scope and pass it along. There's no need for it. Look at the db instance as a global symbol that your APP relies on. This will give you better code completion since your IDE will be able to read tables and methods.

### Don't wait for db.open() to complete.
Once db.open() has been called you can start using it. Any operation will be queued until the database becomes open or fails. If open() fails, your db operation will fail with the same error - so you wont miss it!

### Map Javascript Classes to Your Object Stores

When you declare your object stores (`db.version(1).stores({...})`), you only specify nescessary indexes, not all properties. A good practice is to have a more detailed class declaration for your persistant classes. Not only to function as documentation of what is being stored, but also to help the IDE with autocomplete when working on your persistant objects.

#### Reuse existing classes

    var db = new Dexie("MyAppDB");

    db.version(1).stores({
        folders: "++id,&path",
        files: "++id,filename,extension,folderId"
    });

    function Folder(path, description) {
        this.path = path;
        this.description = description; 
    }

    function File(filename, extention, parentFolderId) {
        this.filename = filename;
        this.extention = extention;
        this.folderId = parentFolderId;
    }

    File.prototype.getFullPath = function (trans) {
        var file = this;
        return (trans || db).folders.get(this.folderId, function (folder) {
            return folder.path + "/" + file.filename + (file.extension || "");
        });
    }

    db.folders.mapToClass(Folder);
    db.files.mapToClass(File);
    
    db.open();

#### Declare classes using Dexie's [declareClass()](WriteableTable.declareClass)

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

    var File = db.files.defineClass({
        id: Number,
        filename: String,
        extension: String,
        folderId: Number
    });
    
