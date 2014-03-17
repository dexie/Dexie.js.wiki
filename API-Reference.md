### All Classes
* [Collection](Collection)
* [Dexie](Dexie)
* [Promise](Promise)
* [Table](Table)
* [Transaction](Transaction)
* [Version](Version)
* [WhereClause](WhereClause)
* [WriteableCollection](WriteableCollection) extends [Collection](Collection)
* [WriteableTable](WriteableTable) extends [Table](Table)
* [WriteableTransaction](WriteableTransaction) extends [Transaction](Transaction)

### Tutorials

#### Instantiation
    var db = new Dexie("MyDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.error(function(e) { console.error(e); }); // In case open() fails, log the error.
    db.open(); // At this point, the interaction with indexedDB starts happening.

#### Add Items
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: true});

#### Query Items
    db.friends.where("isCloseFriend").equals(true).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("age").between(20, 25).each(function(friend) {
        console.log("Found young friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
        console.log("Found Josephine: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsAnyOf(["Josephine", "Ylva"]).each(function(friend) {
        console.log("Found: " + JSON.stringify(friend));
    });

Full list of query methods: [WhereClause](WhereClause)

Additional query options: [Collection methods](WriteableCollection)

#### Working with Asynchronic APIs
Dexie.js is an asynchronic API. In synchronic APIs, errors are normally handled using exceptions. This is very convinient because you code on without doing error checking everywhere and instead catch exceptions on a higher level. Asynchronic APIs normally use success- and error events to signal back when operation complete. Since indexedDB uses a combination of exceptions and error events to notify the caller, it is quite cumbersome to code against it using correct error handling - you need both to do try..catch and request.onerror for each and every request. Dexie.js solves this by working with ECMAScript6 compliant [Promises](http://www.html5rocks.com/en/tutorials/es6/promises/) making error handling as easy as it is on a synchronous API with try..catch error handling.

#### Working with [Promises](http://www.html5rocks.com/en/tutorials/es6/promises/)
Promise based APIs (such as Dexie.js) will look more like synchronous APIs than event based APIs, but instead of returning the result, it will return an instance of [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). ECMAScript6 promises has two methods: [then()](Promise.then) and [catch()](Promise.catch). These methods expects a callback to call when the operation succeeds or fails respectively. All asynchronic methods in Dexie returns a Promise instance and this makes the API way more easy to use, as you will see in our examples.

#### Exception Handling
With Dexie, in contrary to indexedDB, there is one single way to catch exceptions - through the Promise.catch() method. Nowhere do you need to do a standard try..catch(). The reason for this is to not enforce the caller to need to think about several ways of error handling. When you work with transactions, you will also get the benefit of being able to catch all errors in one single place - at the end of the transaction, instead of having to catch() every promise of each database operation.

#### Working With Transactions
Whenever you want to do more than a single operation, you simplify your code by using transactions. By working with transactions, you get the following benefits:
* If modifying database and any error occur, every modification will be rolled back!
* You may do all write operations synchonically without the need to wait for it to finish before starting the next one (see the 2nd example code below)
* Not a single error will just slip away - you catch all in the final catch() method - both error events and ordinary exceptions of any kind.

Here is how you enter a transaction block:

    db.transaction("rw", db.friends, db.pets).try(function(friends, pets){
        // Use the WriteableTable instances friends and pets as you wish
        // Any database error event that occur will abort transaction and be sent to the catch() method below.
        // The exact same rule if any exception is thrown what so ever.
    }).catch(function (error) {
        // Log or display the error
    });

Notes:
* 'friends' and 'pets' are objectStores registered using [version()](Dexie.version) method.
* Replace `"rw"` should be replaced with `"r"` if you are just going to read from friends.
* Also errors occurring in nested callbacks in the block will be catched by the catch() method as long as the nested callbacks are Dexie Promises (If doing a setTimeout() in the block, the callback of that will not be part of the block, but if doing `pets.where('fur').equals('black').toArray(function(a){...})`, and an exception is thrown within that inner callback, it will indeed be catched by the outer transaction catch!
* It is possible to prohibit the transaction from being aborted if you also catch specific errors. (See [Dexie.transaction](Dexie.transaction) ).

##### Code Example Without Transaction
    db.friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: false })
        .then(function () {
            db.friends.add({ name: "Elna", age: 99, isCloseFriend: true })
                .then(function () {
                    db.friends.where("age").above(65).each(function (friend) {
                        console.log("Retired friend: " + friend.name);
                    }).catch(function (error) {
                        console.error(error);
                    });
                }).catch(function (error) {
                    console.error(error);
                });
        }).catch(function (error) {
            console.error(error);
        });

##### Same Code Example With Transaction
    db.transaction("rw", db.friends).try(function (friends) {
        friends.add({ name: "Ulla Bella", age: 87, isCloseFriend: false });
        friends.add({ name: "Elna", age: 99, isCloseFriend: true });
        friends.where("age").above(65).each(function (friend) {
            console.log("Retired friend: " + friend.name);
        });
    }).catch(function (error) {
        console.error(error);
    });

Conclusion:
1. Transactions make the code easier to read
2. Transactions try..catch blocks catches not only Dexie errors but any exception that may occur in the block
3. Whenever an error occur, the transaction is aborted (unless you add .catch() to the result of a specific operation.

#### How Dexie differs from the native indexedDB API
1. Dexie uses Promises instead of error events making error handling more robust
2. Less lines of code are needed to interact with your database
3. Schema specification is way simpler to do. See [Dexie.version()](Dexie.version)
4. Simplified and enhanced upgrading framework
4. Dexie can work with "real classes" - you may map a constructor function (class) to an objectStore (table) and let all objects that are returned be real instances of that class. The class may have methods that you can call on objects that are retrieved from the database.
5. Using our own invented algorithms on top of the limited indexedDB API, Dexie supports functionality such as case insensitive search, prefix matching, set matching and more. See [WhereClause](WhereClause)
6. Dexie supports logical OR between queries

#### Supported browsers
* IE10+
* Chrome
* Firefox
* Opera 15+
* Android browser
* Blackberry browser
* Opera mobile 16+
* Chrome for Android
* Firefox for Android
* IE Mobile
* Safari (using [IndexedDB Polyfill over WebSql](http://nparashuram.com/IndexedDBShim/)
* IOS Safari (using [IndexedDB Polyfill over WebSql](http://nparashuram.com/IndexedDBShim/)

