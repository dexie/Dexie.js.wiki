### Syntax

    var db = new Dexie(dbName);
    db.version(1).stores({table1: "...", table2: "..."});
    db.open();

    var table1Instance = db.table1;
    var table2Instance = db.table2;

### Type

[ObjectMappableTable](ObjectMappableTable)

### Sample

    var db = new Dexie("MyDB");
    db.version(1).stores({friends: "++id,name,gender", pets: "++id,name,kind"});
    db.open();

    db.friends.add({name: "Simon", gender: "male"});
    db.pets.add({name: "Josephina", kind: "dog"});

