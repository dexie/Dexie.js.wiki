```js
var db = new Dexie("FriendDatabase");

db.version(1).stores({
    friends: "++id,name,age"
});

db.open().catch (function (e) {
    alert ("Oh oh: " + e.stack);
});

db.friends.add({name: "Josephine", age: 21}).then(function(){
    return db.friends.where("age").between(20, 30).toArray();
}).then(function(friends) {
    alert ("Found young friends: " + JSON.stringify(friends));
});

```