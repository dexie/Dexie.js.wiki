### Syntax

    db.table(tableName).schema

### Properties

#### name : String

#### primKey : IndexSpec

#### indexes : Array&lt;IndexSpec&gt;

#### instanceTemplate : Object

#### mappedClass : Function

### Description

Primary key and indexes for the object store ([Table](Table)).

### Sample

    var db = new Dexie("MyDB");
    db.version(1).stores({friends: "++id,name"});

    alert ("Primary key: " + db.friends.schema.primKey.keyPath); // Will alert ("id");
