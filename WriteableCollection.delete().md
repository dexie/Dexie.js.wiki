Deletes all objects in the query.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise)

### Sample

    db.orders.where("state").anyOf("finished", "discarded").or("date").below("2014-02-01").delete()
             .then(function (deletedOrders) {
                 console.log( JSON.stringify(deletedOrders) ):
             });

### Remarks

This method is equivalent to the following:

    collection.each(function (item, cursor) {
        cursor.delete();
    });

