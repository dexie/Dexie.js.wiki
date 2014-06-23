### Syntax

    version.stores(schemaDefinition);

### Parameters
<table>
<tr><td width=200>schemaDefinition : Object</td><td>Object where each key represents the name of an object store and each value represents its schema</td></tr>
</table>

### Return Value

[Version](Version)

### Description 
Specifies tables to be added, altered or deleted in this version. Each key in the schemaDefinition argument represents a table name and each value represents the primary key followed by the list of indexed properties. Note that unlike SQL, you don't need to specify all properties but only the one you wish to index.

To add a table, add another call to [Dexie.version()](Dexie.version()) specifying a higher version number and call [Version.stores()](Version.stores()) with the new table to add and is schema definition. Always keep the code defining previous version as long as you have users out there using it. It will tell the framework how to upgrade those users.

To add, delete or alter an index, add another version and just specify the new schemaDefinition as you want the resulting definition to be. The framework will compare and indexed for users with offer versions running. To delete a table, specify null as value for schemaDefinition. 

### Sample

    var db = new Dexie('MyDatabase');
    db.version(1).stores({
        friends: '++id,name,shoeSize', // Primary Key is auto-incremented (++id)
        pets: 'id,name,kind',          // Primary Key is not auto-incremented (id)
        cars: '++,name',               // Primary Key is auto-incremented but not inbound
        enemies: ',name,*weaknesses'   // Primary key is neither inbound nor auto-incr.
                                       // 'weaknesses' contains an array of entries (*)
    });

### Schema Syntax

<table>
<tr><td>++</td><td>Auto-incremented primary key</td></tr>
<tr><td>&amp;</td><td>Unique</td></tr>
<tr><td>*</td><td>Multi-valued index</td></tr>
<tr><td>[A+B]</td><td>Compound indexes</td></tr>
</table>

### Detailed Schema Syntax
The first entry in the schema string will always represent the primary key.

<table>
<tr><td colspan="3"><i><b>Syntax For Primary Key</b></i></td></tr>
<tr><td>++keyPath</td><td>Autoincrement primary key</td><td>Means that the primary key will be auto-incremented. Primary key must always be unique.</td></tr>
<tr><td>++</td><td>Hidden autoincremented primary key</td><td>Means that primary key is auto-incremented but not visible on the objects.</td></tr>
<tr><td>keyPath</td><td>Dont autoincrement primary key</td><td>Means that primary key can be any type and we have to provide it ourself</td></tr>
<tr><td><i>(blank)</i></td><td>Hidden primary key</td><td>Leaving the first entry blank means that primary key is hidden and not auto-incremented</td></tr>
<tr><td colspan="3"><i><b>Syntax For Indexes</b></i></td></tr>
<tr><td>keyPath</td><td></td><td>Means that keyPath is indexed</td></tr>
<tr><td>&amp;keyPath</td><td>Unique</td><td>Means that keyPath is indexed and keys must be unique</td></tr>
<tr><td>*keyPath</td><td>Multi-valued</td><td>Means that if key is an array, each array value will be regarded as a key to the object.</td></tr>
<tr><td>[keyPath1+keyPath2]</td><td>Compound</td><td>Defining a compound index for keyPath1 and keyPath2</td></tr>
</table>

_NOTE: keyPath represents a property name or a dotted path to a nestled property._

### Detailed Sample

This sample shows how to define the schema of a given version:

    var db = new Dexie("FriendsAndPetsDatabase");
    db.version(1).stores({
        users: "++id,name,&username,*email,address.city",
        relations: "++,userId1,userId2,[userId1+userId2],relation"
    });
    db.open(); 

    db.users.add({
        name: "Zlatan",
        username: "ibra",
        email: [
            "zlatan@ibrahimovic.se",
            "zlatan.ibrahimovic@gmail.com"
        ],
        address: {
            city: "Malmö",
            country: "Sweden"
        }
    });

    db.users.where("email").startsWith("zlatan").distinct().each(function (user) {
        console.log("Found user: " + user.name);
    });

### Detailed Sample Explained

* Table "users" has:
  * an auto-incremented primary key named **id**
  * an index on the **name** property which could be of any type.
  * a unique index on the **username** property
  * a _multi_ index on the **email** proptery, meaning that it allow multiple emails and the possibility to index each of them and find the single user object. _NOTE! This feature lacks support in IE._
  * an index on the netsted property 'address.city'
* Table "relations" doesnt have a "visible" primary key (however, it must have one autoincremented internally)
* Table "relations" has index on the **userId1**, **userId2** and **relation** properties
* Table "relations" has a compound index of the properties **userId1 and userId2 combined** _NOTE! This feature lacks support in IE._

Queries you could do with these indexes:

* `db.users.get(2)` will give you the user with id 2
* `db.users.where('name').startsWithIgnoreCase('da')` - will give you all users starting with "da"
* `db.users.where('username').equals('usrname').first()` - will give you the user with username 'usrname'
* `db.users.where('email').startsWith('david@').distinct()` - will give you the users that have any of their emails starting with 'david@'
* `db.users.where('address.city').equalsIgnoreCase('malmö')` - will give you all users residing in Malmö.
* `db.relations.where('userId1').equals(2)` - will give you all relations that user with id 2 has to other users
* `db.relations.where('relation').anyOf('wife', 'husband', 'son', 'daughter')` - will give you all family relations.
* `db.relations.where('userId1').equals(2).or('userId2').equals(2)` - will give you all relations that user with id 2 has to other users or other users have to user 2
* `db.relations.where('[userId1+userId2]').equals([2,3])` - will give you all the relations that user 1 has to user 2
* `db.relations.where('[userId1+userId2]').equals([2,3]).or('[userId1+userId2]').equals([3,2])` - will give you all the relations that user 1 has to user 2 or user 2 has to user 1.