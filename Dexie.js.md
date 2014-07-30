minimalistic and bullet proof indexedDB library.

***

[Tutorial](Tutorial)

[Samples](Samples)

[API Reference](API Reference)

***

[Forum (google groups)](https://groups.google.com/forum/#!forum/dexiejs)

***

[![Click to download](https://dl.dropboxusercontent.com/u/8907080/dexie/download-button.png)](Download)

***

#### What is Dexie.js?
Dexie.js is a wrapper library for indexedDB.

#### Why is Dexie.js needed?
Dexie solves three main issues with the native IndexedDB API:

 1. Ambivalent error handling 
 2. Poor queries
 3. Code complexity

Let me explain why these three limitations of IndexedDB are so important to solve and how Dexie does that!

##### Ambivalent error handling 
Native IndexedDB can throw an error at you in two different ways. It may throw an exception when you call its API or it may call the *onerror* callback if you provided such. For each request you wish to control the error behavior of, you must point out the *onerror* callback to your handler for that. All this makes it very cumbersome implementing a single query operation if you are concerned about programatical safety and transaction robustness. With Dexie, each asynchronic method returns a standard EcmaScript 6 compliant [Promise](Promise) where you do not only catch error events but also exceptions. Both uncaught errors and exceptions abort the transaction and bubble up to [Transaction](Transaction)'s [Promise](Promise) and if uncatched there, further up to [The database global error event](Dexie.on.error), assuring you could never miss any error or commit a transaction by accident.

##### Poor queries
Native IndexedDB API has a poor set of query methods. Dexie extends the API with case insensitive queries, set matching and logical *OR*. It also simplifies the use of the existing IndexedDB capabilities such as reverse ordering, limiting search results, etc, accessible by writing short, simple, readable and intuitive javascript queries much similar to [LINQ](http://en.wikipedia.org/wiki/Language_Integrated_Query) queries (for those of you who are familiar with that).

##### Code complexity
Without a wrapper library like Dexie, your application code could become unnescessarily complex since you need to write much more lines of code and if correct error handling is important for you, your code will soon become very complex and hard to read and maintain.

Dexie.js aims to be the first-hand choice of a IDB Wrapper Library due to its well thought-through API design, robust [error handling](API-Reference#exception-handling), [extendability](Building Addons), [change tracking awareness](Design#change-tracking) and its extended KeyRange support ([case insensitive search](WhereClause.equalsIgnoreCase()), [set matches](WhereClause.anyOf()) and [or operations](Collection.or())).

#### Please Show me a Hello World Example
    var db = new Dexie("FriendDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.open();
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: 1}).then(function(){
        db.friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
            console.log("Found close friend: " + JSON.stringify(friend));
        });
    });

#### What browsers are supported?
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
* Safari (using [IndexedDB Polyfill over WebSql](http://nparashuram.com/IndexedDBShim/) )
* IOS Safari (using [IndexedDB Polyfill over WebSql](http://nparashuram.com/IndexedDBShim/) )

#### Other competing indexedDB wrappers
* [jquery-indexeddb] (http://nparashuram.com/jquery-indexeddb/)
* [PouchDB](http://pouchdb.com/)
* [db.js] (http://aaronpowell.github.io/db.js/)
* [YDN] (https://github.com/yathit/ydn-db)
* [IDBWrapper] (https://github.com/jensarps/IDBWrapper)

#### Compared to other indexedDB wrappers, what does Dexie.js do different?
* Dexie.js is the first to support __case insensitive__ search, __set matching__ and logical __OR__ operations using own invented algorithms
* Dexie is an API on top of indexedDB only - it's not an abstraction layer towards various backends.
* Dexie doesn't store any metadata - it just works towards standard indexedDB stores as is, and can still do case insensitive searches, set matching and OR operations with excellent performance.
* Performance focused - the API only provides query methods that perform well with indexedDB (no iteration of entire tables just to make a query work)
* Marvellous code completion with VS2012, IntelliJ and other modern IDEs
* Dexie makes it possible to hook into the actual CREATE/UPDATE/DELETE operation taking place underhood, making it possible to write synchronization extensions on top of indexedDB. This is not even possible out-of-the-box with native indexedDB but Dexie makes it possible by emulating some of the methods using other parts of the API where its needed.
* Robust and well thought-through error handling
* Transactions are safer because they abort also when normal exceptions occur, not only DB exceptions.
* Promise/A+ implementation (ECMAScript 6 compliant)
* Minimalistic schema syntax. See [Version.stores()](Version.stores())
* Automatically upgrades your schema between versions - no need to createIndex() or createObjectStore().
* Dexie can work with "real classes" - you may map a constructor function (class) to an objectStore (table) so that any objects retrieved from DB becomes `instanceof` your class - meaning that you can extend your persisted objects with methods by extending the prototype of your constructor.
* Dexie doesn't hide the backend indexedDB objects from the caller.
* Built with extendability in mind


#### How Dexie differs from the native indexedDB API
1. Dexie uses Promises instead of error events making error handling more robust
2. Less lines of code are needed to interact with your database
3. Safer Transactions: Dexie will abort a transaction if any exception occur in your transaction closures - not just when a DB error occur. For example, misspelling a variable in the middle of your transaction would normally make the transaction commit automatically. Dexie makes sure this wouldn't happen.
4. By using our own invented algorithms on top of the limited indexedDB API, Dexie supports functionality such as case insensitive search, prefix matching, set matching, logical OR operations and more. See [WhereClause](WhereClause) and [Collection.or()](Collection.or())
5. Dexie can work with "real classes" - you can map a constructor function (class) to an objectStore (table) and let all objects that are returned be real instances of that class. The class may have methods that you can call on objects that are retrieved from the database.
6. Dexie knows whether a put() operation results in object creation or an update. Its CRUD hooks enables you to monitor and gain full control over what is happening in the database. By using the [Dexie.Observable](Dexie.Observable.js) addon you may also subscribe to database changes in foreigh windows - as with the _storage_ event (onstorage) for localStorage.