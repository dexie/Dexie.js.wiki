Represents a filter on an index or primary key.

### Syntax

See [Table.where())(Table.where())

### Construction

WhereClause constructor is private. Instances are returned from the [Table.where()](Table.where()) method and the [Collection.or()](Collection.or()) method.

### Sample

    db.friends.where("shoeSize").between(40, 45).count(function(count) {
        console.log("I have " + count + " friends with the shoe size between 40 and 45");
    });

### Methods

#### [above()](WhereClause.above())
Returns a collection of objects where index is above given key

#### [aboveOrEqual()](WhereClause.aboveOrEqual())
Returns a collection of objects where index is above or equal given key

#### [anyOf()](WhereClause.anyOf())
Returns a collection of objects where index is equal to any of the keys in given array

#### [below()](WhereClause.below())
Returns a collection of objects where index is below given key

#### [belowOrEqual()](WhereClause.belowOrEqual())
Returns a collection of objects where index is below or equal given key

#### [between()](WhereClause.between())
Returns a collection of objects where index is between given boundaries

#### [equals()](WhereClause.equals())
Returns a collection of objects where index equals given key

#### [equalsIgnoreCase()](WhereClause.equalsIgnoreCase())
Returns a collection of objects where index equals given string-key ignoring case differencies

#### [startsWith()](WhereClause.startsWith())
Returns a collection of objects where index starts with given string-key

#### [startsWithIgnoreCase()](WhereClause.startsWithIgnoreCase())
Returns a collection of objects where index starts with given string-key ignoring case differencies
