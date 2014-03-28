Represents a collection of database objects. Note that it will not contain any objects by itself. The contained object can only be accessable by calling methods like [toArray()](Collection.toArray()) or [each()](Collection.each())

### Construction

Collection constructor is private. Instances are returned from the [WhereClause](WhereClause) methods and some of the [Table](Table) methods.

### Sample

    var collection = db.friends.where("name").equalsIgnoreCase("david");

    collection.each(function(friend) {
        console.log("Found: " + friend.name + " with phone number " + friend.phone);
    });

### Methods

#### [and()](Collection.and())

#### [count()](Collection.count())

#### [desc()](Collection.desc())

#### [distinct()](Collection.distinct)

#### [each()](Collection.each())

#### [eachKey()](Collection.())

#### [eachUniqueKey()](Collection.())

#### [first()](Collection.first())

#### [keys()](Collection.keys())

#### [last()](Collection.last())

#### [limit()](Collection.limit())

#### [offset()](Collection.offset())

#### [or()](Collection.or())

#### [sortBy()](Collection.sortBy())

#### [toArray()](Collection.toArray())

#### [uniqueKeys()](Collection.uniqueKeys())
