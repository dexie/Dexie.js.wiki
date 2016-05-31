This guide tries to get you started for various module loaders and package managers. But we start by showing how to get started without any other library - just your browser and a simple HTML editor.

### Simple HTML

1. [Download dexie.js](https://npmcdn.com/dexie/dist/dexie.js)
2. Create a HTML page
    
    ```html
    <html>
        <head>
            <script src="Dexie.js"></script>
            <script>
                //
                // Define your database
                //
                var db = new Dexie("friends-database");
                db.version(1).stores({
                    friends: 'name,shoeSize',
                    // ...add more stores (tables) here...
                });

                //
                // Open it
                //
                db.open().catch(function (e) {
                    alert ("Open failed: " + e);
                });

                //
                // Put some data into it
                //
                db.friends.put({name: "Nicolas", shoeSize: 8}).then (function(){
                    //
                    // Then when data is stored, read from it
                    //
                    return db.friends.get('Nicolas');
                }).then(function (friend) {
                    //
                    // Display the result
                    //
                    alert ("Nicolas has shoe size " + friend.shoeSize);
                }).catch(function(error) {
                   //
                   // Finally don't forget to catch any error
                   // that could have happened anywhere in the
                   // code blocks above.
                   //
                   alert ("Ooops: " + error);
                });
            </script>
        </head>
    </html>
    ```
3. Open your page in a modern browser such as Chrome, Opera, Firefox, IE10+, Edge or Safari 9. Note: IE/Edge will require the page to be put at a server, not local hard disk.

### NPM

```
npm install dexie --save
```

### Bower

```
bower install dexie --save
```

### browserify

```
var Dexie = require('dexie');
var db = new Dexie('dbname');
...
```

### requirejs

```js
require.config({
    paths: {
        "dexie": "node_modules/dexie/dist/dexie" // or the bower location, or simply https://npmcdn.com/dexie/dist/dexie
    }
});

requirejs(['dexie'], function (Dexie) {
    var db = new Dexie('dbname');
    ...
});
```

### systemjs

```
npm install dexie --save
```

systemjs.config.js
```js

System.config({
    map: {
        'dexie': 'node_modules/dexie/dist/dexie.js'
    },
    packages: {
        'dexie': { format: 'amd' } // or 'cjs'
    }
});
```

### typescript

* Use npm to install dexie `npm install dexie --save`
* Make sure tsconfig has `{ moduleResolution: 'node' }`

#### How to obtain typings

Typings are delivered with the package. **DON'T**:use tsd or typings to add dexie's type definitions. They are bundled with the lib and pointed out via package.json's `typings` property.

