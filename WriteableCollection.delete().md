Deletes all objects in the collection.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise)

### Remarks

This method is equivalent to the following:

    collection.each(function (item, cursor) {
        cursor.delete();
    });

