This guide tries to get you started for various module loaders and package managers. But we start by showing how to get started without any other library - just your browser and a simple HTML editor.

### Simple HTML

1. Create a HTML page
    
    ```html
    <html>
        <head>
            <script src="https://npmcdn.com/dexie/dist/dexie.js"></script>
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
2. Open your page in Chrome, Opera, Firefox, IE10+, Edge or Safari. Note: IE/Edge will require the page to be put at a server, not local hard disk.


That's all for how to get started! Done.

### NPM and webpack

NPM is nice so that you keep track of versions and dependencies for your app. It's also a perfect platform to use when using commonjs modules and webpack.

Start by initing your new npm package. CD to a brand new dir and do:

```
npm init
```
Just press enter on all questions. Now you have a package.json file to work with.

Install dexie:
```
npm install dexie --save
```
This will modify your package.json to put dexie in the dependencies list.

After having installed dexie via npm you can use whatever module system to consume it. However, I'm gonna show how to use webpack to include dexie as a commonjs module.

Install webpack:
```
npm install webpack -g
```

Write your javascript file (index.js or whatever) that uses dexie:

index.js
```js
var Dexie = require('dexie');
var db = new Dexie('hellodb');
db.version(1).stores({
    tasks: '++id,date,description,done'
});

Dexie.spawn(function*() {
    var id = yield db.tasks.put({date: Date.now(), description: 'Test Dexie', done: 0});
    console.log("Got id " + id);
    // Now lets add a bunch of tasks
    yield db.tasks.bulkPut([
        {date: Date.now(), description: 'Test Dexie bulkPut()', done: 1},
        {date: Date.now(), description: 'Finish testing Dexie bulkPut()', done: 1}
    ]);
    // Ok, so let's query it
    
    var tasks = yield db.tasks.where('done').above(0).toArray();
    console.log("Completed tasks: " + JSON.stringify(tasks, 0, 2));

    // Ok, so let's complete the 'Test Dexie' task.
    yield db.tasks
        .where('description')
        .startsWithIgnoreCase('test dexi')
        .modify({done: 1});

    console.log ("All tasks should be completed now.");
    console.log ("Now let's delete all old tasks:");

    // And let's remove all old tasks:
    yield db.tasks
        .where('date')
        .below(Date.now())
        .delete();

    console.log ("Done.");

}).catch (err => {
    console.error ("Uh oh! " + err.stack);
});
```

Now, create a HTML page:

index.html
```html
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <script type="text/javascript" src="bundle.js" charset="utf-8"></script>
    </body>
</html>
```

As you can see, the page just includes a file called bundle.js. That is the file that webpack will generate when doing the following command:

```
webpack ./index.js bundle.js
```

Now your done to open your web page in a browser. If you're on the Edge browser, you cant just open the page from your file system because it would block indexedDB. You could use the nice module `http-server` to start a local web server and access it from there.

```
npm install -g http-server
http-server .
```
Now start a browser towards http://localhost:8080/ and press F12 to view the console log output.


### Bower

Dexie can also be installed via bower.

```
bower install dexie --save
```

### requirejs

requirejs doesn't find modules with tha magic that goes with npm and webpack. So you have to update your require config accordningly:

```js
require.config({
    paths: {
        "dexie": "node_modules/dexie/dist/dexie" // or the bower location, or simply https://npmcdn.com/dexie/dist/dexie
    }
});

// And to consume it:
requirejs(['dexie'], function (Dexie) {
    var db = new Dexie('dbname');
    ...
});
```

### systemjs

System.js is also not that magic as npm and webpack. You need to configure both its location and its module type. Here's how to do that:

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

### Typescript

With typescript it's super-easy. Just make sure you use npm to install dexie and that you have a tsconfig file with  `{ moduleResolution: 'node' }`.

* Use npm to install dexie `npm install dexie --save`
* Make sure tsconfig has `{ moduleResolution: 'node' }`

That's it!

#### How to obtain typings

Typings are delivered with the package. **DON'T**:use tsd or typings to add dexie's type definitions. They are bundled with the lib and pointed out via package.json's `typings` property.

