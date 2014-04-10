Updates existing object in the object store with given changes

### Syntax

    table.update(key, changes)

### Parameters
<table>
<tr><td>key</td><td>Primary key</td></tr>
<tr><td>changes</td><td>Object containing the key paths to each property you want to change.</td><td></td></tr>
</table>

### Return Value

[Promise](Promise) with value 1 (= key was found and object updated) or 0 (key was not found and nothing was updated)

### Remarks

Similar to SQL UPDATE. The difference between _update()_ and _put()_ is that _update()_ will only apply given changes to the object while _put()_ will replace the entire object. Another difference is that in case key is not found, _put()_ would create a new object while _update()_ wont change anything. The returned Promise will NOT fail if key was not found but resolve with value 0.

Equivalent to ´WriteableTable.where(":id").equals(key).modify(changes);´

### Sample

    db.friends.update(2, {}

### See Also
[WriteableCollection.modify()](WriteableCollection.modify())

[WriteableTable.put()](WriteableTable.put())
