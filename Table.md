The Table class represents an IDBObjectStore.

### Inheritance Hierarchy

* Table
  * [WriteableTable](WriteableTable)

### Properties

#### [name](Table.name)
The name of the object store represented by this Table instance.

#### [schema](Table.schema)
The table schema of this object store.

### Events

#### [when('creating')](Table.when("creating"))

#### [when('reading')](Table.when("reading"))

#### [when('updating')](Table.when("updating"))

#### [when('deleting')](Table.when("deleting"))

### Methods

#### [get()](Table.get())
Retrieve object by primary key.

#### [where()](Table.where())
Retrieve objects using a query.

#### [count()](Table.count())
Count all objects.

#### [limit()](Table.limit())
Get the first N objects in store.

#### [each()](Table.each())
Iterate all objects in store.

#### [toArray()](Table.toArray())
Get an array containing all objects in store.

#### [toCollection()](Table.toCollection())
Get a [Collection](Collection) containing all objects in store.

#### [orderBy()](Table.orderBy())
Return a Collection instance ordered by given index.

#### [mapToClass()](Table.mapToClass())
Map this table to javascript constructor function.

#### [defineClass()](Table.defineClass())
Define a javascript constructor function and map to this table.

### See Also
#### [Collection](Collection)
