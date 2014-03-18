### The Dexie class
Dexie is the only 'public' class. In a browser environment this means that Dexie.js will only modify window with window.Dexie. In Node.js, this means that Dexie is the exported symbol of the module. You create an instance of Dexie that will represent your application database.

    // Create your instance
    var db = new Dexie("MyDatabase"); 

    // Define your schema
    db.version(1).stores({
        myObjectStore1: "primaryKey, index1, index2, ...",
        myObjectStore2: "primaryKey, index1, index2, ...",
        ...
    });

    // Open the database
    db.open();

Dexie, as its backend indexedDB implementaion, is an asynchronic database, meaning that any operation that requires a result wont be returned directly. Instead all such operations will return a [Promise](http://www.html5rocks.com/en/tutorials/es6/promises/).

Dexie also supports queing operations, meaning you can start using the database directly after db.open() has been called even if open() has not finished yet. In case open() fails, queued operations will immediately fail with the error event from the open request. This means that you dont need to do catch() on db.open() since the error will be catched by any request towards the database.

### The Table classes

[Table](Table) and its subclass [WriteableTable](WriteableTable) represents an object store. Table instances can be transactional or non-transactional. On your Dexie instance you will have direct access to non-transactional instances of WriteableTable for each object store you have defined on `db.version(x).stores(objectStores)`.

    var db = new Dexie("FriendsAndPetsDB");
    db.version(1).stores({friends: "id++,name,isCloseFriend", pets: "id++,name,kind"});
    db.friends.add({name: "Ingemar Bergman", isCloseFriend: false});
    db.pets.add({name: "Josephina", kind: "dog", fur: "too long right now"});

As you can see, `db.friends` and `db.pets` are instances of [WriteableTable](WriteableTable) that you can operate on directly.

[Table](Table) and [WriteableTable](WriteableTable) are the entrypoints for doing all operations to your object stores, such as querying, adding, putting, deleting, clearing and modifying your data.

Since modern javascript IDEs now have very good code completion facilities, you get a benefit of coding by starting to type:

![Code completion in VS2012 IDE](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion1.png)

And when typing ahead to friends, the IDE will guide you further:

![Code completion in VS2012 IDE](https://dl.dropboxusercontent.com/u/8907080/dexie/codecompletion2.png)

This goes on also for Promise callbacks where your IDE will know the type of your input arguments to your callbacks.

Why is this so important? It's because the chance of miss-spelling your objects become significally lower! You will code faster and better.

### The Transaction classes

In case you are going to do more than a single operation on your database, you should always use transactions. [Transaction](Transaction) and its subclass [WriteableTransaction](WriteableTransaction) represents transaction objects. When working with transactions you get the following benefits:

