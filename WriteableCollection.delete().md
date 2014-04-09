Deletes all objects in the query.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise)

### Sample

    db.orders.where("state").anyOf("finished", "discarded").delete();

### Remarks

This method is equivalent to the following:

    collection.each(function (item, cursor) {
        cursor.delete();
    });

