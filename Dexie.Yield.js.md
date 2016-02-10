If you target modern browsers like Chrome, Opera, Firefox or Edge, including Android WebView and Chrome for Mobile, or if you transpile your code from ES6 to ES5, there's no reason to not start using dexie-yield addon.

The principle is simple:

1. import 'dexie-yield'
2. Use spawn() or async() to enable a synchronous-like programming style.
3. Each method that returns a Promise can be awaited using 'yield'. Exactly the same way as ES7's async/await is going to work. Dexie's spawn() method is to prefer due to it's compatibility with IndexedDB's transactions and Dexie's PSD scopes, which is not the case for async/await yet.

Sample use
```js
import {Dexie} from 'dexie';
import {async, spawn} from 'dexie-yield';

export var db = new Dexie('testdb');

db.version(1).stores({
    people: '++id,name,age',
    assets: '++id,ownerId,assetName'
});

spawn(function*() {

    //
    // Write your synchronous-like code within a spawn() block
    //

    // Add a person:
    let id = yield db.people.add({name: 'Foo', age: 34});
    // Add two assets that links to the newly added person:
    db.assets.bulkAdd([
        {assetName: "car", ownerId: id},
        {assetName: "house", ownerId: id}
    ]);

    // Now, list all people and their assets:
    let people = yield db.people.toArray();
    for (let i=0; i<people.length; ++i) {

        let assets = yield db.assets
                .where('ownerId').equals(people[i].id)
                .toArray();

        console.log(`${people[i].name}'s assets: ${assets.map(a => a.assetName).join(',')}`);
    }


}).then(function() {

   //
   // spawn() returns a promise that completes when all is done.
   //
   console.log("Complete");

}).catch(function(e) {

   //
   // If any error occur in DB or plain exceptions, you
   // may catch them here.
   //
   console.error("Failed: " + e);

});

```

Source: [https://github.com/dfahlander/Dexie.js/tree/es6/addons/dexie-yield](https://github.com/dfahlander/Dexie.js/tree/es6/addons/dexie-yield)

Will soon be incorporated into the master branch.
