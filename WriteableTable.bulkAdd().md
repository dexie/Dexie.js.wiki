*Since 1.3.0*

Adds objects to the object store.

### Syntax

    table.bulkAdd(items)

### Parameters
<table>
<tr><td>items</td><td>Array of objects to add</td><td></td></tr>
</table>

### Return Value

[Promise](Promise)

### Remarks

Add given array of objects to store.

If you have a large number of objects to add to the object store, bulkAdd() is a little faster than doing add() in a loop. The object store needs to have inbound keys in order for bulkAdd to work - i.e. you're table schema must not start with an empty key.

```js
var db = new Dexie("test");
db.version(1).stores({
    tableWithInboundKeys: "id,x,y,z",
    tableWithoutInboundKeys: ",x,y,z"
});
```

### See Also
[WriteableTable.add()](WriteableTable.add())
