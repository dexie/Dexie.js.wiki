Return a collection of all items in table ordered by given index.

### Syntax

    table.orderBy(index)

### Parameters
<table>
<tr><td>index: String</td><td>Primary key or index to use for sorting. Special string ":id" will always order by the primary key.</td></tr>
<tr><td>callback: Function</td><td>function (array) { }</td><td><i>optional</i></td></tr>
</table>

### Return Value

[Collection](Collection)

### Remarks

Returns an unfiltered collection sorted by the index or primary key that is specified in given argument. Note that you can only specify an indexed property here or the primary key. If you want 
to sort by an unindexed proptery, use [Collection.sortBy()](Collection.sortBy()) instead.

### See Also

[Collection.sortBy()](Collection.sortBy())
