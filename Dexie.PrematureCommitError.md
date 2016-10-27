### Inheritance Hierarchy
*Since 2.0.0*

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [Dexie.DexieError](DexieError)
    * Dexie.PrematureCommitError

### Description 
Happens when the indexedDB transaction commits before the promise returned by your transaction scope is resolved or rejected.

### Solution:

1. Make sure to never call other async APIs from within a transaction.
2. If your code must support a wide range of browsers (IE, Firefox, Safari), make sure to always use Dexie.Promise instead of a polyfilled or built-in promise. This is because there is a bug in many browsers where Promise is incompatible with indexedDB. See [Issue 317](https://github.com/dfahlander/Dexie.js/issues/317).

DON'T DO THESE THINGS:

```js
db.transaction ('rw', db.friends, function () {
    return fetch(someUrl); // fetch() is a non-indexedDB async API.
});

db.transaction ('rw', db.friends, function () {
    return new Promise (resolve => {
        setTimeout(resolve, 100); // setTimeout is non-indexedDB async API.
    });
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

Due to the incompability between indexedDB and native Promise, async / await should only be used if:

1. You are using Typescript. Dexie 2.0.0 will make Typescript use Dexie.Promise in its await implementation, so it's safe.
2. You are just targeting Edge, Opera, Chrome or Electron (these environmnets don't suffer from [Issue 317](https://github.com/dfahlander/Dexie.js/issues/317))

If none of these above pullets apply, you should avoid using async / await withing transactions and instead use yield, as samplified below and explained in [Simplify with yield](https://github.com/dfahlander/Dexie.js/wiki/Simplify-with-yield).

```js
import Dexie from 'dexie';

function putFriends() {
    return Dexie.spawn(()=> {
        yield db.transaction('rw', db.friends, function* () {
            yield db.friends.put({name: "Foo"});
            yield db.friends.put({name: "Bar"});
        });
    });
});

```


