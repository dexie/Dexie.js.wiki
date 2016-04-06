### Simple HTML

1. [Download Dexie.js](https://raw.githubusercontent.com/dfahlander/Dexie.js/master/dist/latest/Dexie.js)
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
3. Open your page in Chrome, Opera, Firefox or IE. Note: IE will require the page to be put at a server, not local hard disk.

### NPM

```
npm install dexie
```

### Bower

```
bower install dexie
```


