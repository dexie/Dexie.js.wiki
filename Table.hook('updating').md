### Syntax

    db.[tableName].hook('updating', function (modifications, primKey, obj, transaction) {
        // You may use transaction to do additional database operations.
        // If you make changes to given modifications set, make sure to return the changed
        // modification instance. Otherwise do not return any value.
    });

### Parameters
<table>
<tr><td>modifications</td><td>Object of keyPaths and values that is about to be applied as a patch to the existing object. Changes made to this object will not affect the update operation unless the object is also returned as return value.</td></tr>
<tr><td>primKey</td><td>The primary key of the object being updated</td></tr>
<tr><td>obj</td><td>Object that is about to be updated. This object MUST NOT be modified. Instead modify the _modifications_ object by setting your desired keyPath as key and your desired value as value and then return the modified modifications object.</td></tr>
<tr><td>transaction</td><td><a href="Transaction">Transaction</a> instance.</td></tr>
</table>

### Return Value

The subscriber function must either return nothing (_undefined_) or the given _modifications_ instance. If _modifications_ instance is changed, function MUST return the modified _modifications_ instance. Else, return nothing (_undefined_). Any other return value will result in non-deterministic behavior. If modifying the _modificatoins_ argument and returning it, this will affect what will be modified in database. The rule of returning either _undefined_ or the _modifications_ instance is due to that the implementation will need to clone the _modifications_ when it has been changed but otherwise not. If you do not want to change any modification, you should not return any value.

### Description

This event is called whenever an existing database object is being updated (through any of the [WriteableTable.update()](WriteableTable.update()) or [WriteableCollection.modify()](WriteableCollection.modify()) methods. Calling [WriteableCollection.modify()](WriteableCollection.modify()) will not only result in this event being triggered if the parameter _changes_ is an object and not a function. If it is a function it could replace the object or delete it and the corresponding events would be triggered ("deleted" and/or "created").

A subscriber may use the given `transaction` object to do additional operations on the database. The chain of operations can be considered atomic since the subscriber can work on the same transaction as being used for updating the object. If any exception or database error event occur, the entire transaction will abort.

### Error Handling

If subscriber throws an exception, the update operation will fail and the caller of the update operation will get the failure as a Promise rejection that may be catched/handled or not. If the caller of the update operation does not catch the excetion using Promise.catch(), the transaction will be aborted.

If a database operation initiated by the subscriber, results in a failure, the transaction will be aborted no matter if the origin caller of the update operation calls catch() or not. However, the origin caller will recieve your error if catching transaction failures, but then the transaction has already aborted. If you as the implementor of the subscriber want to ignore errors resulting from your operations, you may catch() your database operations to prohibit transaction from being aborted. However, it is normally better to let the transaction abort in case a failure of your database operation would impinge database consistancy.

### Use Cases of the CRUD events

Dexie CRUD events can be used to implement several addons to Dexie such as:
* Server Synchronization
* Automatic primary key generation
* Views
* Full-text search or other custom indexes
* etc.

Internally the `hook('reading')` event is used by the methods [Table.defineClass()](Table.defineClass()) and [Table.mapToClass()](Table.mapToClass()) in order to make all objects retrieved from database inherit a given class using prototypal inheritance.

### See Also

[Table.hook('creating')](Table.hook('creating'))

[Table.hook('reading')](Table.hook('reading'))

[Table.hook('deleting')](Table.hook('deleting'))
