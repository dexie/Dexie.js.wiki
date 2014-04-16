### Syntax

    db.[tableName].when('creating', function (primKey, obj) {});

### Description

This CRUD event is called whenever an object is actually created in the database.

