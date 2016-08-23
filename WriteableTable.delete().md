Delete object from store.

### Syntax

    table.delete(primaryKey)

### Parameters
<table>
<tr><td>primaryKey</td><td>Primary key of the object to delete</td></tr>
</table>

### Return Value

[Promise](Promise) that resolves successfully no matter if a record was deleted or not. Rejection happens when the provided key is not a valid key (not a Number, String, Date or Array<Number | String | Date>).

### Remarks

Deletes the object and resolves or rejects the returned promise when done.

### See Also
[WriteableCollection.delete()](WriteableCollection.delete())

[WriteableTable.clear()](WriteableTable.clear())

[Dexie.delete()](Dexie.delete())

