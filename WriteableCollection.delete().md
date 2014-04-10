Deletes all objects in the query.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise) where result is an array of arrays [key, value] of all deleted objects.

### Sample

    db.orders.where("state").anyOf("finished", "discarded").or("date").below("2014-02-01").delete()
             .then(function (deletedOrders) {
                 console.log( JSON.stringify(deletedOrders) ):
             });

### Remarks

This method is equivalent to the following:

    var deletedRecords = [];
    collection.each(function (item, cursor) {
        deletedRecords.push([cursor.key, cursor.value]);
        cursor.delete();
    }).then (function () {
        return deletedRecords;
    });

