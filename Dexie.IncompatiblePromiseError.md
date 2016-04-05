### Inheritance Hierarchy

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [Dexie.DexieError](DexieError)
    * Dexie.IncompatiblePromiseError

### Description 

Happens when returning an incompatible Promise from a transaction scope. You need to verify that you are only using Dexie.Promises for all async code withing any transaction scope.

Dexie.Promises are compatible with other Promises, but in transaction scopes you must use Dexie.Promise only. Outside transaction scopes, you are free to mix with other promises. The reason is that Dexie's transaction scope needs to do the following:

* Make sure indexedDB transactions aren't committed too early
* Keep track of currently ongoing transaction for the particular scope.
* Detect whether a promise was uncaught and if so, abort the transaction.

### Solution:

Don't do:

```js
db.transaction ('rw', db.friends, function() {
    return Promise.all ([ // Promise.all() doesn't work.
        db.friends.put({name: "Foo"}),
        db.friends.put({name: "Bar"})
    ]);
});

```

Instead, do:

```js

db.transaction ('rw', db.friends, function() {
    return Dexie.Promise.all ([  // Always use Dexie.Promise in transaction scopes
        db.friends.put({name: "Foo"}),
        db.friends.put({name: "Bar"})
    ]);
});

```

### Solution for async / await

When using async / await, the standard proposal states that it should implicitly use the 'Promise' that is declared at the scope your async function is declared. This is also how it is implemented in both babel and typescript.

Easiest Solution: Make your Dexie-facing module use Dexie.Promise for all async/await statements in current module.

```js
import Dexie from 'dexie';
let Promise = Dexie.Promise; // Make async work with transactions in current module

async function putFriends() {
    await db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });
});

```

If you want to mix with other promises in the same module, you can just declare Promise where needed - the same level as where you call db.transaction():

```js
import Dexie from 'dexie';

async function putFriends() {

    // Make async/await work with transactions below current scope
    let Promise = Dexie.Promise;

    await db.transaction('rw', db.friends, async () => {
        await db.friends.put({name: "Foo"});
        await db.friends.put({name: "Bar"});
    });
}

// The final result will be standard promise. And this is ok.
assert (putFriends() instanceof window.Promise); 

```

