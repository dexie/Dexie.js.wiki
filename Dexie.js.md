an indexedDB wrapper to rely on.

[Tutorial](Tutorial)

[API Reference](API Reference)

#### What is Dexie.js?
Dexie.js is a wrapper library for indexedDB.

#### Why is Dexie.js needed?
IndexedDB is a well architectured API that makes browser database possible with least-possible implementation requirements, still supporting transactional requests, upgrading control and indexed searches. However, IndexedDB is designed for implementors on first hand, for API users on second hand. It is hard to write qualitative code towards indexedDB without a wrapper library.

#### Please Show me a Hello World Example
    var db = new Dexie("FriendDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.open();
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: true}).then(function(){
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

#### Other indexedDB wrappers to check out if not satisfied with Dexie.js
* [jquery-indexeddb] (http://nparashuram.com/jquery-indexeddb/)
* [PouchDB](http://pouchdb.com/)
* [db.js] (http://aaronpowell.github.io/db.js/)
* [YDN] (https://github.com/yathit/ydn-db)
* [IDBWrapper] (https://github.com/jensarps/IDBWrapper)

#### Compared to other indexedDB wrappers, what does Dexie.js do different?
* Dexie.js is the first to support __case insensitive__ search, __set matching__, logical __OR__ operations and more.
* Written for modern browsers only (See supported browser above)
* Robust and well thought-through error handling
* Marvellous code completion in VS2012, IntelliJ and other modern IDEs
* Uses an ECMAScript 6 compliant Promise/A+ implemetation
* Uses function scope for transactions --> more reliable error handling
* Robust and well thought-through upgrade handling
* Simpel and readable API makes your code more readable and less error-prone.
* Schema specification is way simpler to do. See [Tutorial](Tutorial)
* Dexie can work with "real classes" - you may map a constructor function (class) to an objectStore (table) so that any objects retrieved from DB be `instanceof` the mapped class.
* Dexie doesnt hide the backend indexedDB objects from the caller.
* Built with extendability in mind - it is easy to extend Dexie - either by deriving it or by extending its prototyped API.


#### How Dexie differs from the native indexedDB API
1. Dexie uses Promises instead of error events making error handling more robust
2. Less lines of code are needed to interact with your database
3. Schema specification is way simpler to do. See [Tutorial](Tutorial)
4. Simplified and enhanced upgrading framework
4. Dexie can work with "real classes" - you may map a constructor function (class) to an objectStore (table) and let all objects that are returned be real instances of that class. The class may have methods that you can call on objects that are retrieved from the database.
5. Using our own invented algorithms on top of the limited indexedDB API, Dexie supports functionality such as case insensitive search, prefix matching, set matching and more. See [WhereClause](WhereClause)
6. Dexie supports logical OR between queries

