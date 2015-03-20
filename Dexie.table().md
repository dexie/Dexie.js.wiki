### Syntax

    db.table(storeName)

### Parameters
<table>
<tr><td>storeName : String</td><td>The name of the store to retrieve</td></tr>
</table>

### Return Value

[WriteableTable](WriteableTable)

### NOTES

The current transaction state will affect the resulting WriteableTable instance returned. So do not store the result of this property somewhere else beacuse then it stop executing its operations within the current transaction scope at the time you do operations on it. See [this post](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!topic/dexiejs/KMscUiu5pSg) that explains a bit of that.
