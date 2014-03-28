### Syntax

    db.transaction(mode, table, [table2], [tableN], ..., callback)

where db is an instance of [Dexie](Dexie)

### Parameters
<table>
<tr><td>mode : String</td><td>"r" = readonly or "rw" = readwrite</td></tr>
<tr><td>table : <a href="Table">Table</a></td><td>Object store to include in transaction</td></tr>
<tr><td>table2 : <a href="Table">Table</a></td><td> -- " -- </td></tr>
<tr><td>tableN, ... : <a href="Table">Table</a></td><td> -- " -- </td></tr>
<tr><td>callback : Function</td><td>function (table, table2, tableN, ..., transaction) {...}</td></tr>
</table>

### Return Value

[Promise](Promise)

### Sample

