Start filtering the object store by creating a [WhereClause](WhereClause) instance.

### Syntax

    table.where(indexOrPrimaryKey)

### Parameters
<table>
<tr><td>indexOrPrimaryKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a>. Special string ":id" will always represent the primary key.</td></tr>
</table>

### Description
Returns a [WhereClause](WhereClause) based on given index or primary key. The returning WhereClause can be used to build a query on how to extract objects from the database using any of the methods in [WhereClause](WhereClause)

### Return Value

[WhereClause](WhereClause)

### Sample

     db.friends.where("name").equalsIgnoreCase("david").each(function (friend) {
         console.log("Found: " + friend.name + ". Phone: " + friend.phoneNumber);
     }).catch(function (error) {
         console.error(error);
     });

### See Also

[WhereClause](WhereClause)
