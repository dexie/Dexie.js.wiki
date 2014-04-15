### Without Transaction
    var db = new Dexie("FriendDatabase");
    db.version(1).stores({
        friends: "++id,name,age,isCloseFriend"
    });
    db.open();
    db.friends.add({name: "Josephine", age: 21, isCloseFriend: true}).then(function(){
        db.friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
            console.log("Found close friend: " + JSON.stringify(friend));
        });
    });

### Using Transaction
    var db = new Dexie("FriendDatabase");
    db.version(1).stores({
        friends: "++id,name,age,isCloseFriend"
    });
    db.open();
    db.transaction("rw", db.friends, function (friends) {
        friends.add({name: "Josephine", age: 21, isCloseFriend: true});
        friends.where("name").equalsIgnoreCase("josephine").each(function(friend) {
            console.log("Found close friend: " + JSON.stringify(friend));
        });
    });

