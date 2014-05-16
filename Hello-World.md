    var db = new Dexie("FriendDatabase");
    db.version(1).stores({
        friends: "++id,name,age"
    });
    db.open();
    db.friends.add({name: "Josephine", age: 21}).then(function(){
        db.friends.where("age").between(20, 30).each(function(friend) {
            console.log("Found young friend: " + JSON.stringify(friend));
        });
    });

