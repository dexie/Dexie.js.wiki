Represents a collection of database objects with posibility to modify or delete all objects in the collection. Note that this instance will not contain any objects by itself. The contained object can only be accessable by calling methods like [toArray()](Collection.toArray()), [each()](Collection.each()), [modify()](WriteableCollection.modify()) or [delete()](WriteableCollection.delete()).

### Inheritance Hierarchy

* [Collection](Collection)
  * WriteableCollection

### Construction

WriteableCollection constructor is private. Instances are returned from the [WhereClause](WhereClause) methods and some of the [WriteableTable](WriteableTable) methods.

### Sample

    // Execute a query that makes all "david" get a canonical casing "David":
    db.friends.where("name").equalsIgnoreCase("david").modify({name: "David"});

### Methods

#### [delete()](WriteableCollection.delete())
Delete all objects in the collection

#### [modify()](WriteableCollection.modify())
Modify all objects in the collection with given properties or function.

### Methods derived from [Collection](Collection)

#### [and()](Collection.and())
Add JS based criteria to collection

#### [count()](Collection.count())
Get the number of items in the collection

#### [desc()](Collection.desc())
Sort in descending order

#### [distinct()](Collection.distinct)
Remove duplicates of items with same primary key

#### [each()](Collection.each())
Execute query and call a function for each item

#### [eachKey()](Collection.())
Execute query on the index or primary key being used and call a function for each key

#### [eachUniqueKey()](Collection.())
Execute query on the index or primary key being used and call a function for each unique key

#### [first()](Collection.first())
Get the first item in the collection

#### [keys()](Collection.keys())
Retrieve an array containing all keys of the collection (index or primary key depending on where() clause)

#### [last()](Collection.last())
Get the last item in the collection

#### [limit()](Collection.limit())
Limit the result to given number of items

#### [offset()](Collection.offset())
Ignore N items before given offset and return the rest

#### [or()](Collection.or())
Logical OR operation

#### [sortBy()](Collection.sortBy())
Execute query and get an array with the results sorted by given property

#### [toArray()](Collection.toArray())
Execute query and get an array with the results sorted by the index used in the where() clause

#### [uniqueKeys()](Collection.uniqueKeys())
Retrieve an array containing all unique keys of the collection (index or primary key depending on where() clause)
