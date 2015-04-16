This array contains functions that extends Dexie. An addon may register itself in Dexie.addons by using `Dexie.addons.push(fn)`. Example:

    (function(){

        function ForEachAddon (db) {
            // Makes it possible to use forEach() instead of each() on collections.
            db.Collection.prototype.forEach = db.Collection.prototype.each;
        }
    
        Dexie.addons.push(ForEachAddon);
    })();

### AMD and CommonJS

Addons with support for AMD or CommonJS will not register themselves to Dexie.addons automatically if following that pattern. So if you are including Dexie and its addons as AMD or CommonJS modules, they will not register themselves automatically into Dexie.addons as examplified below.

When using requirejs:
```js
require(['Dexie','Dexie.Observable','Dexie.Syncable'],

    function (Dexie, dexieObservable, dexieSyncable) {
        var db1 = new Dexie('dbname', {
            // Always specify explicitely wich addons to include
            addons: [dexieObservable, dexieSyncable]
        });
        var db2 = new Dexie('dbname');
        // db2 will have no addons active.
    });

```

But when using script includes, addons will register themselves to Dexie.addons so that omitting the addons option will default to having them activated.

```html
<script src="Dexie.js"></script>
<script src="Dexie.Observable.js"></script>
<script src="Dexie.Syncable.js"></script>
<script>
    // db1 will have the addons activated automatically
    var db1 = new Dexie('dbname');
    // db2 will not have any addons activated
    var db2 = new Dexie('dbname', {addons: []}); 
</script>
```

