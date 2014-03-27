A WriteableTable with the [mapToClass()](ObjectMappableTable.mapToClass()) and [defineClass()](ObjectMappableTable.defineClass()) methods.

### Inheritance Hierarchy (prototype)

* [Table](Table)
  * [WriteableTable](WriteableTable)
    * [ObjectMappableTable](ObjectMappableTable)

### Methods

#### [mapToClass()](ObjectMappableTable.mapToClass())

#### [defineClass()](ObjectMappableTable.defineClass())

### Methods derived from WriteableTable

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

### Methods derived from Table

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
