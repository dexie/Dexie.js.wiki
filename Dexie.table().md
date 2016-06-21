### Syntax

    db.table(storeName)

### Parameters
<table>
<tr><td>storeName : String</td><td>The name of the store to retrieve</td></tr>
</table>

### Return Value

[WriteableTable](WriteableTable)

### NOTES

In Dexie version < 1.4.0, the current transaction state did affect the resulting WriteableTable instance returned. Since version 1.4.0 and above, always the same table instance will be returned, so it is now safe to store the resulting table in a variable and use it whenever you need it.

