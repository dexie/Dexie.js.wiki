The WriteableTable class represents an IDBObjectStore opened from an "rw" transaction or retrieved from [Dexie.table()](Dexie.table())

### Inheritance Hierarchy

* [Table](Table)
  * WriteableTable

### Methods

#### [add()](WriteableTable.add())
Insert an object into store.

#### [update()](WriteableTable.update())
Update existing object with given changes

#### [put()](WriteableTable.put())
Replace or insert an object into store.

#### [delete()](WriteableTable.delete())
Delete an object from store.

#### [clear()](WriteableTable.clear())
Clear store.

#### [modify()](WriteableTable.modify())
Apply given changes on each object in store.

### Methods derived from [Table](Table)

#### [get()](Table.get())
Retrieve object by primary key.

#### [where()](WriteableTable.where())
Retrieve objects using a query.

#### [count()](Table.count())
Count all objects.

#### [limit()](Table.limit())
Get the first N objects in store.

#### [each()](Table.each())
Iterate all objects in store.

#### [toArray()](Table.toArray())
Get an array containing all objects in store.

#### [orderBy()](WriteableTable.orderBy()) _(overridden)_
Return a WriteableCollection instance ordered by given index.

#### [mapToClass()](Table.mapToClass())
Map this table to javascript constructor function.

#### [defineClass()](Table.defineClass())
Define a javascript constructor function and map to this table.

