### All Classes
* [Collection](Collection)
* [Dexie](Dexie)
* [Promise](Promise)
* [Table](Table)
* [Transaction](Transaction)
* [Version](Version)
* [WhereClause](WhereClause)
* [WriteableCollection](WriteableCollection) extends [Collection](Collection)
* [WriteableTable](WriteableTable) extends [Table](Table)
* [WriteableTransaction](WriteableTransaction) extends [Transaction](Transaction)

### Tutorials

#### Instantiation
    var db = new Dexie("MyDatabase");
    db.version(1).stores({friends: "++id,name,age,isCloseFriend"});
    db.error(function(e) { console.error(e); }); // In case open() fails, log the error.
    db.open(); // At this point, the interaction with indexedDB starts happening.

#### Add Items
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: true});

#### Query Items
    db.friends.where("isCloseFriend").equals(true).each(function(friend) {
        console.log("Found close friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("age").between(20, 25).each(function(friend) {
        console.log("Found young friend: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
        console.log("Found Josephine: " + JSON.stringify(friend));
    });
#####
    db.friends.where("name").equalsAnyOf(["Josephine", "Ylva"]).each(function(friend) {
        console.log("Found: " + JSON.stringify(friend));
    });

Full list of query methods: [WhereClause](WhereClause)

Additional query options: [Collection methods](WriteableCollection)

#### Working With Transactions

