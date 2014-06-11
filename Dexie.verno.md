### Syntax

    db.verno

### Type

Number (readonly)

### Description

Version number of the database (read-only). Only valid once the database as finished opening (after on('ready') event). If [db.version()](Dexie.version()) has been used to specify versions and schemas, this property will contain the highest value of the registered versions. If opening the database withough specifying [db.version()](Dexie.version()) and schemas, the database will read the version of the existing database.



