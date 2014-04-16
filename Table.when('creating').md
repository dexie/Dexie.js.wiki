### Syntax

    db.[tableName].when('creating', function (primKey, obj) {});

### Description

This event is called whenever an object is being added into the database no matter which method is used. When calling [WriteableTable.add()](WriteableTable.add()), it will always be called. But when calling [WriteableTable.put()](WriteableTable.put()) it will only be called if the operation results in an object creation. If it would result in replacing an existing object, a sequence of when('deleting') and when('creating') will be triggered.

