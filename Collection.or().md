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
     .sortBy("shoeSize")

### Implementation Details

This is implemented using parallell query execution and duplicate removals. For details, read [this article](http://www.codeproject.com/Articles/744986/How-to-do-some-magic-with-indexedDB)
