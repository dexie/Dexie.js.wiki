### Syntax

    collection.or(indexOrPrimaryKey)

### Parameters
<table>
<tr><td>indexOrPrimaryKey: String</td><td>Name of an index or primary key registered in <a href="Version.stores()">Version.stores()</a></td></tr>
</table>

### Return Value

[WhereClause](WhereClause)

### Sample

     db.friends.where("name").equalsIgnoreCase("david").or("shoeSize").above(40)



