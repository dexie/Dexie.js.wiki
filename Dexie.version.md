### Syntax

    db.version(versionNumber)

### Parameters
<table>
<tr><td>versionNumber : Number</td><td>The version to declare</td></tr>
</table>

### Return Value

[Version](Version)

### Sample

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        friends: "++id,name,age,sex",
        pets: "++id,name,kind"
    });
    db.open(); 

    db.transaction("rw", db.friends, db.pets, function (friends, pets) {
        friends.add({name: "David", age: 40, sex: "male"});
        friends.add({name: "Ylva", age: 39, sex: "female"});
        pets.add({name: "Josephina", kind: "dog"});

        friends.where("name").equalsIgnoreCase("david").each(function(friend) {
            console.log("Found friend: " + friend.name);
        });
        pets.where("kind").anyOf("dog", "cat").each(function(pet) {
            console.log("Found dog or cat: " + pet.name);
        });
    }).catch (function (e) {
        console.error(e.stack || e);
    });

### Methods

