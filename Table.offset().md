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

### Limitations

In combination with the [or()](Collection.or()) method, the offset() method insensical for [or()](Collection.or()):ed collections since the sort order of the result will be undefined ([or()](Collection.or()) is working on multuple different indexes in parallell). Instead, use [sortBy()](Collection.sortBy()) and then slice the resulting array from requested offset.

### Performance Notes

If executed on simple queries, the native IDBCursor.advance() method will be used (fast execution). If advanced queries are used, the implementation have to execute a query to iterate all items and ignore N items using a JS filter.

#### Examples where offset() will be fast

* db.[table].offset(N)
* db.[table].where(index).equals(value).offset(N)
* db.[table].where(index).above(value).offset(N)
* db.[table].where(index).below(value).offset(N)
* db.[table].where(index).between(value).offset(N)
* db.[table].where(index).startsWith(value).offset(N)

#### Examples where count() will have to count manually:

* db.[table].where(index).equalsIgnoreCase(value).offset(N)
* db.[table].where(index).startsWithIgnoreCase(value).offset(N)
* db.[table].where(index).anyOf(valueArray).offset(N)
* db.[table].where(index).above(value).and(filterFunction).offset(N)

### See Also

#### [Collection.offset()](Collection.offset())

#### [Collection.limit()](Collection.limit())

