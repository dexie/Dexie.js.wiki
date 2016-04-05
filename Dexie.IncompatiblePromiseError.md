### Inheritance Hierarchy

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [Dexie.DexieError](DexieError)
    * Dexie.IncompatiblePromiseError

### Description 

Happens when returning an incompatible Promise from a transaction scope.

Dexie.Promises are compatible with other Promises, but in transaction scopes you must use Dexie.Promise only. Outside transaction scopes, you are free to mix with other promises. The reason is that Dexie's transaction scope needs to do the following:

* Make sure indexedDB transactions aren't committed too early
* Keep track of currently ongoing transaction for the particular scope.
* Detect whether a promise was uncaught and if so, abort the transaction.

### Solution:
```js

db.transaction ('rw', db.friends, function() {
    // Always use Dexie.Promise in the scope:
    return Dexie.Promise.all ([  
        db.friends.put({name: "Foo"}),
        db.friends.put({name: "Bar"})
    ]);
});

```

### When using async / await

```js
function putFriends() {
    // Important! Have this line at same level as the call to db.transaction(),
    // or at your module's top level.
    let Promise = Dexie.Promise; // Make async use Dexie.Promise!
    return db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });
});
```

...or:

```js
import Dexie from 'dexie';
let Promise = Dexie.Promise;

function putFriends() {
    return db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });
});
```
