Returns a Collection (ordered by primary key), where the first N items in the obsject store are ignored.

### Syntax

    db.[table].offset(N)

### Parameters
<table>
<tr><td>N: Number</td><td>A positive (or zero) Number specifying how many records to ignore</td></tr>
</table>
### Return Value

[Collection](Collection)

### Remarks

This method is equivalent to:

    db.[table].toCollection().offset(N)

or:

    db.[table].orderBy(':id').offset(N)

### Performance Notes



### See Also

#### [Collection.offset()](Collection.offset())

#### [Collection.limit()](Collection.limit())

