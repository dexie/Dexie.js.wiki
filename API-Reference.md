## All Classes
#### [Dexie](Dexie)
#### [Transaction](Transaction)

## All Methods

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

