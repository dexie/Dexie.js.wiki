Start filtering the object store by creating a [WhereClause](WhereClause) instance.

### Syntax

    table.where(indexOrPrimaryKey)

### Parameters
<table>
<tr><td>indexOrPrimaryKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a>. Special string ":id" will always represent the primary key.</td></tr>
</table>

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
