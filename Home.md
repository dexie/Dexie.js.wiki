# Dexie.js

Dexie.js is a database for the browser.

#### API Reference
[API Reference and tutorials](API Reference)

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
