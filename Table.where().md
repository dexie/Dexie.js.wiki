Start filtering the object store by creating a [WhereClause](WhereClause) instance.

### Syntax

```javascript
table.where(indexOrPrimaryKey)

// Dexie 2.0.0:
table.where(keyPathArray);
table.where({keyPath1: value1, keyPath2: value2, ...});
```

### Parameters
<table>
<tr><td>indexOrPrimaryKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a>. The special string ":id" represents the primary key.</td></tr>
  <tr>
    <td>keyPathArray</td>
    <td>Strings identifying keyPaths to filter on. Must match a compound index or primary key.</td>
  </tr>
  <tr>
    <td>keyPath1, keyPath2, ...</td>
    <td>Strings identifying keyPath to filter on</td>
  </tr>
  <tr>
    <td>value1, value2, ...</td>
    <td>Values to match</td>
  </tr>
</table>

### Description

If a string, or array of strings was provided (indexes or primary keys), this method returns a [WhereClause](WhereClause) based on given index(es) or primary key(s). The returned WhereClause can be used to build a query on how to extract objects from the database using any of the methods in [WhereClause](WhereClause). An array of strings represents [compound indexes](Compound Index).

If a plain object containing criterias was provided, this method returns a [Collection](Collection) filtered using given criterias. If providing a single criteria, the keyPath must match with an index. If providing multiple criterias, it is recommended to have a [compound index](Compound Index) containing all of the keyPath (in arbritary order), but it is not required. If no [compound index](Compound Index), at least one of the keyPaths must match a simple index. If Dexie.debug=true and not having compound index of all provided keyPaths, a console.warn() will give a hint on how to index this query properly.

### Return Value

[WhereClause](WhereClause) if string was provided

[Collection](Collection) if object was provided.

### Sample

```javascript
db.friends.where("name").equalsIgnoreCase("david").each(function (friend) {
    console.log("Found: " + friend.name + ". Phone: " + friend.phoneNumber);
}).catch(function (error) {
    console.error(error);
});
```

```js
db.friends.where({name: "David"}).each(friends => {
    console.log("Found: " + friend.name + ". Phone: " + friend.phoneNumber);
}).catch(error => {
    console.error(error.stack || error);
});
```

### See Also

[WhereClause](WhereClause)

[Collection](Collection)
