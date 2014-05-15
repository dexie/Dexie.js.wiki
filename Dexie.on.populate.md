### Syntax

    db.on("populate", function (transaction) {});

### Parameters
<table>
<tr><td>transaction: <a href="Transaction">Transaction</a></td><td>Transaction object to work with</td></tr>
</table>

### Description

The populate event occurs only once in a database' lifetime - in case the database was not present on the client when db.open() was called, and the object stores was needed to be created.

When upgrading database, on("populate") will NOT be called since it was already called before when database was created in the previous version. In case you change the code that subscribes to the populate event between versions, you should add an upgrade function to the new version that upgrades earlier populated data.

The populate event is fired during an onupgradeneeded event and before db.open() has been successfully committed. In case an exception is thrown or an error event happens during the populate event, the entire database creation will be aborted and db.open() will fail.

### Sample

    var db = new Dexie("MyDB");
    db.version(1).stores({friends: "id++,name,gender"});
    db.on("populate", function(trans) {
        trans.table("friends").add({name: "Josephina", gender: "unisex"});
    };
    db.open();


### See Also

[The Populate Event](Design#the-populate-event)
