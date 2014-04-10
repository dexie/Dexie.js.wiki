Updates existing object in the object store with given changes

### Syntax

    table.update(key, changes)

### Parameters
<table>
<tr><td>item</td><td>Object to add</td><td></td></tr>
<tr><td>key</td><td>Primary key</td><td><i>optional</i></td></tr>
</table>

### Return Value

[Promise](Promise) with value 1 (= key was found and object updated) or 0 (key was not found and nothing was updated)

### Remarks

If an object with the same primary already exist, it will be replaced with given object. If it does not exist, it will be added.

### See Also
[WriteableTable.update()](WriteableTable.update())

[WriteableTable.add()](WriteableTable.add())

[WriteableTable.modify()](WriteableTable.modify())
