## Use a good IDE with code completion
Dexie works very well with the following IDEs:
* Visual Studio 2012 or above
* IntelliJ

With good autocomplete features you dont need to look at this wiki since your IDE will guide you. Also, you wont misspell any store name.

## Declare your Dexie instance right away
Dont wait for DOMReady or document.onload event before creating your db instance! It's simply not needed.

## Declare your Dexie instance globally
Have a JS file where you create your Dexie instance, define its schema and call db.open()
`appdb.js:`
    var db = new Dexie("MyAppDB");
    db.version(1).stores({
        table1: "...",
        table2: "..."
    });
    db.open();

Dont hide you Dexie instance in a function scope and pass it along. There's no need for it. Look at the db instance as a global symbol that your APP relies on. This will give you better code completion since your IDE will be able to read tables and methods.

## Don't wait for db.open() to complete.
Once db.open() has been called you can start using it. Any operation will be queued until the database becomes open or fails. If open() fails, your db operation will fail with the same error - so you wont miss it!

