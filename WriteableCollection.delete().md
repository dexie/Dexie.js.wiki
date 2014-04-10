Deletes all objects in the query.

### Syntax

    collection.delete()

### Return Value

[Promise](Promise) where result is an array of arrays [key, value] of all deleted objects. If any object fails to delete, entire operation will fail and transaction aborted unless the returned Promise is catched.

### Error Handling
If not catching returned Promise, any error will abort transaction. This also applies for direct access without a transaction() block, since the operation still use a transaction internally. This means that if just a single object fails to be deleted, all deletions will be aborted.

If you catch the returned Promise, you recieve an Error object containing the following properties:
<table>
<tr><td>failures</td><td>Array of Error objects of all errors that have occurred</td></tr>
<tr><td>failedRecords</td><td>Array of failed records. Each record is an array of [key, object]</td></tr>
<tr><td>deletedRecords</td><td>Array of successfully deleted records. Each record is an array of [key, object]</td></tr>
</table>

If you catch the returned Promise, the transaction will NOT be aborted.

If you do not catch the returned Promise, the transaction will be aborted.

If you want to log the error but still abort the transaction, you must encapsulate the operation in a transaction() block and catch the transaction instead.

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

