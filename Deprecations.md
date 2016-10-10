## Transaction.table (tableName)
Deprecated since Dexie v1.5.

Reason: Returned table is no longer bound to given transaction. As of Dexie 1.4, there are only a single WriteableTable
instance per ObjectStore in the database.

Workaround: Use [Dexie.table()](Dexie.table()) instead the same way you would have used Transaction.table().

## Transaction.tables
Deprecated since Dexie v1.5.

Reason: Collection of tables are no longer bound to given transaction.

Workaround: See code snipped below:

```js
trans.storeNames.map(name => db.table(name))
```

Note: The workaround returns Array<WriteablTable> whilst Transaction.tables property contained a map between
table names and instances.

## Transaction.error (callback)
Deprecated since Dexie v1.5

Reason: It's just a rarely used sugar for trans.on('error', callback).

Workaround: Use [Transaction.on('error', callback)](Transaction.on.error)

## Transaction.complete (callback)
Deprecated since Dexie v1.5

Reason: It's just a rarely used sugar for trans.on('complete', callback).

Workaround: Use [Transaction.on('complete', callback)](Transaction.on.complete)

