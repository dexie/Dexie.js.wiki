**_NOTE: This is an experimental method that may replace [Dexie.transaction()](Dexie.transaction()) in a future version. The difference from [Dexie.transaction()](Dexie.transaction()) is that with this method, you will alwas do db.[table] to access a [Table](Table) instance. With [Dexie.transaction()](Dexie.transaction()) you have to use [Table](Table) instance provided as arguments to your callback._**

### Syntax

    db.transact(mode, table(s), callback);

### Parameters

<table>
<tr><td>mode</td><td>"rw" (readonly) or "r" (readwrite)</td></tr>
<tr><td>table(s)</td><td>Table instances or table names to include in transaction. You may either provide multiple arguments after each other, or you may provide an array of tables. Each argument or array item must be either a <a href="Table">Table</a> instance or a string.</td></tr>
<tr><td>callback</td><td>Function to execute with the transaction. Note that since number of arguments may vary, the callback argument will always be the last argument provided to this method.</td></tr>
</table>

### Return Value

[Promise](Promise) that will resolve when the transaction has committed. It will resolve with the return value of the callback (if any). If transaction fails or is aborted, the promise will reject.

### Description

Enter a database transaction.

### Sample

    //
    // Define Database:
    //
    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(2).stores({
        friends: "++id,name,isCloseFriend,*pets,*cars",
        pets: "++id,name,kind,daddy",
        cars: "++id,brand,model,owner"
    });
    db.open();

    //
    // Enter Transaction that will add some friends, pets and cars to DB:
    //
    db.transact("rw", db.friends, db.pets, db.cars, function() {
        // Since mode is "rw", we can add objects to the object stores
        db.friends.add({name: "Måns", isCloseFriend: 1}, pets: [], cars: []);
        db.friends.add({name: "Nils", isCloseFriend: 1}, pets: [], cars: []);
        db.friends.add({name: "Jon", isCloseFriend: 1}, pets: [], cars: []);
        db.friends.add({name: "David", isCloseFriend: 1}, pets: [], cars: []);

        // In case you need to access the transaction object, here's an example of that:
        db.currentTransaction.on("abort", function() {
            console.log("Transaction aborted");
        });

        // Since we are in a transaction, we can query the table right away.
        // If this was not in a transaction, we would have to wait for all three add() operations
        // to complete before querying it if we would like to get the latest added data.
        db.friends.where("isCloseFriend").equals(1).each(function(friend){
            console.log("Found close friend: " + friend.name);
            // Any database error event that occur will abort transaction and be sent to the catch() method below.
            // The exact same rule if any exception is thrown what so ever.
        });

        // Now add a pet and a car to a user:
        db.friends.where('name').equals("David").first(function (friend) {
            // Found "David". Now add a pet to him:
            return db.pets.add({name: "Josephina", kind: "dog", daddy: friend.id});
        }).then(function (petId) {
            // Pet added. Now update the 'pets' property of David: (still only in memory)
            friend.pets.push(petId);
            // Also add a car:
            return db.cars.add({brand: "Volvo", model: "V60", owner: friend.id});
        }).then(function(carId) {
            // Now update the 'cars' property of David and finally update David into DB:
            friend.cars.push(carId);
            db.put(friend);
        });
    }).catch(function (error) {
        // Log or display the error
        console.error(error);
    });

#### Reusing Transaction from External Functions

Consider the following function:

    function getDaddyOfPet (petId) {
        return db.pets.get(petId).then(function (pet) {
            return db.friends.get(pet.daddy);
        });
    }

It returns a Promise that will resolve with the Friend object belonging to given petId (since we assume that pets may have a daddy property that would be a primary key in the friends table). Now, if you have a transaction block in another function that will call getDaddyOfPet(), the function will automatically reuse the current transaction:

    db.transact('r', function (db.friends, db.pets) {
        getDaddyOfPet(2).then(function (friend) {
            alert(JSON.stringify(friend));
        });
    });

... then the function will run within your transaction. This is happening automatically. It requires you to include any table that your called functions may need! If not the called functions will fail:

    db.transact('r', function (db.friends) {
        getDaddyOfPet(2).then(function (friend) {
            alert(JSON.stringify(friend));
        })).catch(function(err) {
            // Will end up here with the error "db.pets not included in transaction".
        };
    });

### Parallell Transactions

It may seem like the current running transaction is a static property ([db.currentTransaction](Dexie.currentTransaction)), and that you could only be able to run one transaction at a time. However, that is not the case. ([db.currentTransaction](Dexie.currentTransaction)) is a Promise-Local Static variabel (as Thread-local Data is working) which means that it will always be working in the context of your transaction and any sub-promises you create in that block, but outside your block and in any other callback or event, the variable will be something else.

Here is a sample of how to launch three parallell transactions:

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(2).stores({
        friends: "++id,name,isCloseFriend,*pets",
        pets: "++id,name,kind,daddy",
        cars: "++id,brand,model"
    });
    db.open(); 

    // Transaction 1: 
    db.transact(function('rw', db.friends, db.pets, function () {
        // Add the dog "Josephina" to database.
        db.pets.add({name: "Josephina", kind: "dog"}).then(function (petId) {
            // Dog successfully added. Now add a friend that should own the dog:
            db.friends.add({name: "David", isCloseFriend: 1, pets: [petId]}).then(function(friendId) {
                // Successfully added friend. Now let's update the pet with a "daddy" member
                db.pets.update(petId, {daddy: friendId});
            });
        });
    });

    // Transaction 2 (will run in parallell):
    db.transact(function('rw', db.cars, function() {
       db.cars.add({brand: "Volvo", model: "V60"});
    });

    // Transaction 3 (will run in parallel):
    db.transact(function('r', db.friends, db.pets, function() {
        db.friends.toArray(function (friendsArray) {
            // friendsArray may be empty because this transaction runs before Transaction 1 or 2 has
            // completed.
        });
    });

Note that on every then() clause in a transaction, db.currentTransaction will always point at the current transaction of that particual transaction block. This also applies to external function calls. db.currentTransaction will be the same for each promise created in the callback no matter if you create the promise with new Dexie.Promise() or execute a db method that returns a Promise.

#### Spawning a parallell operation

Once you have entered a transaction any database operation done in the transaction will reuse the same transaction. If you want to explicitely spawn another transaction from within your current transaction, you could either setTimeout(), setImmediate() or [Dexie.spawn()](Dexie.spawn()).

    db.transact('rw', db.friends, function () {
        // Use setTimeout(), setImmediate() or Dexie.spawn() to launch a parallell
        // transaction from within your current transaction.
        setTimeout(function () {
            db.transact('r', db.pets, function() {
                // This transaction will run in parallell.
            });

            db.pets.toArray(function (){}); // This operation will also launch in parallell.
        }, 0);
    });

