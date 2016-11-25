### Syntax

```js
version.upgrade (upgraderFunction);
```

### Parameters
<table>
  <tr>
    <td>upgraderFunction</td>
    <td>Callback function with signature <code>function(transaction){}</code> where <code>transaction</code> is an instance of <code>WriteableTransaction</code></td>
  </tr>
</table>

### Return Value
[Version](Version)

### Sample

```js
var db = new Dexie("FriendsAndPetsDatabase");

db.version(1).stores({
    friends: "++id,name,age,sex"
});

db.version(2).stores({
    friends: "++id,name,birthdate,sex"
}).upgrade (function (trans) {
    var YEAR = 365 * 24 * 60 * 60 * 1000;
    trans.friends.toCollection().modify (function (friend) {
        friend.birthdate = new Date(Date.now() - (friend.age * YEAR));
        delete friend.age;
    });
});

db.open(); 
```

### See Also

[Database Versioning](Design#database-versioning)
