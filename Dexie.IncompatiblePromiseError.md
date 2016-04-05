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

### Solution for async / await

```js
import Dexie from 'dexie';
let Promise = Dexie.Promise; // Make async use Dexie.Promise everywhere in current module

async function putFriends() {
    let result = await db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });

    assert (result instanceof Dexie.Promise);
    ...
});
```

...or just where you need it:

```js
import Dexie from 'dexie';

async function putFriends() {

    // Make async/await work with transactions below current scope
    let Promise = Dexie.Promise;

    await db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });

    assert (result instanceof window.Promise);
    ...
}

```


