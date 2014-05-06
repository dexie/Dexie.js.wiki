Modify a property in an object given a key path and value.

### Sample

    var obj = {
        name: "Kalle",
        address: {
            street: "East 13th Street",
            city: "New York"
        }
    };
    
    Dexie.setByKeyPath(obj, "address.street", "Elm Street");
    alert (Dexie.getByKeyPath(obj, "name")); // Will alert ("Kalle");
    alert (Dexie.getByKeyPath(obj, "address.street")); // Will alert ("Elm Street");

