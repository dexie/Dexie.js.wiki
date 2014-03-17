## [Dexie](Dexie)
#### [version(verNo)](Dexie.version)
Specify the database schema (object stores and indexes) for a certain version.

#### [on()](Dexie.on)
Subscribe to events

#### [ready()](Dexie.ready)
Subscribe to the ready event.

#### [error()](Dexie.error)
Subscribe to the error event.

#### [open()](Dexie.open)
Open database and make it start functioning.

#### [transaction()](Dexie.transaction)
Start a database transaction

#### [close()](Dexie.close)
Close the database

#### [delete()](Dexie.delete)
Delete the database

## [Transaction](Transaction)

#### [on()](Transaction.on)
Subscribe to events

#### [complete()](Transaction.complete)
Subscribe to the complete event

#### [error()](Transaction.error)
Subscribe to the error event

#### [abort()](Transaction.abort)
Abort transaction

#### [table()](Transaction.table)
Get a [Table](Table) instance representing one of your object stores specified in [Dexie.version](Dexie.version)

#### [transaction.&lt;table-name&gt;](Transaction.table-shortcut)
Shortcut for accessing your [Table](Table) instance with current transaction.

## [Table](Table)
The Table class represents an IDBObjectStore.

#### [get()](Table.get)
Retrieve object by primary key.

#### [where()](Table.where)
Retrieve objects using a query.

#### [count()](Table.count)
Count all objects.

#### [limit()](Table.limit)
Get the first N objects in store.

#### [each()](Table.each)
Iterate all objects in store.

#### [toArray()](Table.toArray)
Get an array containing all objects in store.

#### [orderBy()](Table.orderBy)
Return a Collection instance ordered by given index.

## [WriteableTable](WriteableTable) (extends [Table](Table))
The WriteableTable class represents an IDBObjectStore opened from an "rw" transaction.

#### [get()](Table.get)
Retrieve object by primary key.

#### [where()](WriteableTable.where)
Retrieve objects using a query.

#### [count()](Table.count)
Count all objects.

#### [limit()](Table.limit)
Get the first N objects in store.

#### [each()](Table.each)
Iterate all objects in store.

#### [toArray()](Table.toArray)
Get an array containing all objects in store.

#### [orderBy()](Table.orderBy)
Return a Collection instance ordered by given index.

#### [add()](WriteableTable.add)
Insert an object into store.

#### [put()](WriteableTable.put)
Update or insert an object into store.

#### [delete()](WriteableTable.delete)
Delete an object from store.

#### [clear()](WriteableTable.clear)
Clear store.

#### [modify()](WriteableTable.modify)
Apply given changes on each object in store.

