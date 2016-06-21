### Syntax

    db.table(storeName)

### Parameters
<table>
<tr><td>storeName : String</td><td>The name of the store to retrieve</td></tr>
</table>

### Return Value

[WriteableTable](WriteableTable)

### NOTES

In Dexie version < 1.4.0, the current transaction state did affect the resulting WriteableTable instance returned. Since version 1.4.0 and above, you can store the resulting table and reuse it whenever you need it. It will adapt to the ongoing transaction when being used.

