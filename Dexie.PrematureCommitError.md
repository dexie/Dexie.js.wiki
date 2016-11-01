### Inheritance Hierarchy
*Since 2.0.0*

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [Dexie.DexieError](DexieError)
    * Dexie.PrematureCommitError

### Description 
This exception will be thrown when the indexedDB transaction commits before the promise returned by your transaction scope is resolved or rejected.

### Solution:

1. Make sure to never call other async APIs from within a transaction
2. Always use the global Promise (or Dexie.Promise) inside transactions.

For example, don't do these things:

```js
db.transaction ('rw', db.friends, () => {
    return fetch(someUrl); // fetch() is a non-indexedDB async API.
});

db.transaction ('rw', db.friends, () => {
    return new Promise (resolve => {
        setTimeout(resolve, 100); // setTimeout is non-indexedDB async API.
    });
});
```
*Dont call setTimeout() or any other async API from inside a transaction.*


```js
let Promise = require('bluebird');
db.transaction('r', db.friends, () => {
    return new Promise((resolve, reject) => {
        db.friends.get(1).then(resolve, reject);
    });
});
```
*Don't use 3-rd part promises within transactions. Must only use Dexie.Promise or the built-in promise (window.Promise / self.Promise / global.Promise) within transactions.*

Interactions with API:s other than Dexie's should be done outside transactions. For example if you need to fetch data from a REST API, do that before entering the transaction. And if you need to call REST API based on a database query, do that when your transaction completes.

```js

async function sample() {
    let restData = await fetch(someUrl);
    let dbResult = await db.transaction('rw', db.someTable, async ()=> {
        let changedItems = await db.someTable
            .where('changeDate').above(lastSyncDate)
            .toArray();

        await db.someTable.bulkPut(restData);

        return changedItems;
    });
    await fetch(someUrl, {method: 'POST', body: dbResult});
}
```
In this trivial sync-sample, the fetch() API is only called from outside the transaction.