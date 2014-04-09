Return a collection of all items in table ordered by given index.

### Syntax

    table.orderBy(index)

### Parameters
<table>
<tr><td>index: String</td><td>Name of a property or sub property to use for sorting. Special string ":id" will always represent the primary key.</td></tr>
<tr><td>callback: Function</td><td>function (array) { }</td><td><i>optional</i></td></tr>
</table>

### Return Value

[Collection](Collection)

### Remarks

Returns an unfiltered collection sorted by the index or primary key that is specified in given argument.

### See Also

[Collection.sortBy()](Collection.sortBy())
