Same as [toArray()](Collection.toArray()) but with manual sorting applied to the array.

### Syntax

    collection.sortBy(keyPath)

### Parameters
<table>
<tr><td>keyPath: String</td><td>Name of a property or sub property to use for sorting.</td></tr>
</table>

### Return Value

### Remarks

Items in a Collection is naturally sorted by the index or primary key that was used in the [where()](Table.where()) clause. However, if you need sorting on another property than the index, you can use this method to do so. Also, if [Collection.or()](Collection.or()) has been used, the Collection is no longer sorted unless you use this method.

