Modifies all objets in the collection

### Syntax

    collection.modify(changes)

### Parameters
<table>
<tr><td>changes : Object or Function</td><td>Changes to apply on all objects in the collection.
<ul><li>If Object is supplied, each key is the path to a property to change and each value is the new value to set</li>
<li>If Function is supplied, the given function gets the object to modify as argument. When function has returned, the framework will update the given object to database with the changes made on it.
</td></tr>
</table>

### Return Value

[Promise](Promise)

### Remarks

Applies given changes to all objects in the collection. For all keys in given changes, its value will be set or added to all objects. If the value is a function, the function will be called for each object and the return value of the function will be set as value on the obejct.

### Sample

    db.transaction("rw", db.friends, function (friend) {
        // Mark bigfoots:
        friends.where("shoeSize").aboveOrEqual(47).modify({isBigfoot: true});
    
        // Log all bigfoots.
        // Since in transaction, and prev operation is a write-operation, the below operation will be
        // stalled until above operation completes, ensuring we get the result after the modification.
        friends.where("bigfoot").equals(true).each(function(friend) {
            console.log(friend.name);
        });
    }).catch (function (e) {
        console.error(e);
    });

### Another Sample

    // Convert all shoeSize from european to american size:
    db.friends.modify({
        shoeSize: function (friend) {
            return friend.shoeSize * 0.31; // (incorrect formula, but anyway...)
        }
    });

