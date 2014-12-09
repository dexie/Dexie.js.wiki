### Simple HTML

1. [Download Dexie.js](https://raw.githubusercontent.com/dfahlander/Dexie.js/master/dist/latest/Dexie.js)
2. Create a HTML page
    
    ```html
    <html>
        <head>
            <script src="Dexie.js"></script>
            <script>
                // Define your database
                var db = new Dexie("friends-database");
                db.version(1).stores({
                    friends: 'name,shoeSize'
                });
                db.open();

                // Put some data into it
                db.friends.put({name: "Nicolas", shoeSize: 8}).then(function(){
                    
                    // Read from it
                    return db.friends.get('Nicolas', function(friend) {
                        alert ("Nicolas has shoe size " + friend.shoeSize);
                    });

                }).catch(function(error) {

                   // Always end with a final catch():
                   alert ("Ooops: " + error);
                });
            </script>
        </head>
    </html>
    ```
3. Open your page in Chrome, Opera, Firefox or IE. Note: IE will require the page to be put at a server, not local hard disk.

### Bower

TBD.

### NPM

TBD.
