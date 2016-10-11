## Transaction.error (callback)
Deprecated since v1.5.0

Obsolete since: v2.0.0

Reason: It's just a rarely used sugar for trans.on('error', callback). Was never documented on wiki and has never been used in any sample or unit test.

Workaround: Use [trans.on('error', callback)](Transaction.on.error)

## Transaction.complete (callback)
Deprecated since Dexie v1.5

Obsolete since: v2.0.0

Reason: It's just a rarely used sugar for trans.on('complete', callback). Was never documented on wiki and has never been used in any sample or unit test.

Workaround: Use [trans.on('complete', callback)](Transaction.on.complete)

## Transaction.table (tableName)
Deprecated since v1.5.0

Will go obsolete in: v3.0.0

Reason: Returned table is no longer bound to given transaction. As of Dexie 1.4, there are only a single WriteableTable
instance per ObjectStore in the database.


Workaround: Use [db.table()](Dexie.table()) instead the same way you would have used trans.table().

## Transaction.tables
Deprecated since v1.5.0

Will go obsolete in: v3.0.0

Reason: Collection of tables are no longer bound to given transaction.

Workaround: See code snipped below:

```js
trans.storeNames.map(name => db.table(name))
```

Note: The workaround returns Array<WriteablTable> whilst Transaction.tables property contained a map between
table names and instances.

